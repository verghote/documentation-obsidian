## 1. Définition

La **traçabilité** consiste à enregistrer de manière fiable, horodatée et exploitable les opérations réalisées sur un système, une application ou une base de données, en particulier celles touchant aux données sensibles, aux comptes, aux droits et aux services critiques.

Pour un développeur, la traçabilité ne se limite pas à un `echo` ou un `error_log()` ponctuel lors du débogage : c'est un mécanisme de **preuve** et d'**observabilité** qui permet de reconstruire l'historique d'une action (*qui* a fait *quoi*, *sur quelle ressource*, *depuis où*, *à quel moment* et *avec quel résultat*).

## 2. Objectifs opérationnels et réglementaires

* **Contrôler l'usage et renforcer la responsabilité (*accountability*) :** Savoir quel compte (utilisateur ou service/API) a lu, créé, modifié ou supprimé une ressource sensible.

* **Détecter les comportements anormaux :** Repérer des pics de requêtes, des échecs répétés d'authentification, des tentatives d'accès à des ressources non autorisées (ex. : scan IDOR) ou des modifications nocturnes atypiques, notamment via un **SIEM** (*Security Information and Event Management*).

* **Faciliter la gestion des incidents de sécurité :** Lors d'une intrusion ou d'une fuite de données, les journaux permettent de dater le point d'entrée, d'identifier les comptes ou tables touchés et de circonscrire l'impact.

* **Répondre aux exigences légales et au RGPD :** Documenter les accès et traitements sur les données personnelles, démontrer la sécurité mise en œuvre et faciliter les contrôles ou enquêtes.

* **Permettre l'audit :** Fournir une trace vérifiable lors d'audits internes, de revues de sécurité ou d'enquêtes techniques.

## 3. Mise en place de la traçabilité : ce qu'un développeur doit enregistrer

### Champs essentiels d'un événement de trace

Un événement de sécurité ou d'audit pertinent contient généralement :

* **Horodatage (`timestamp`) :** idéalement en **UTC** au format ISO 8601 (`2026-12-01T18:45:12.340Z`) pour éviter toute ambiguïté de fuseau horaire ou d'heure d'été/hiver.

* **Acteur / utilisateur :** identifiant technique de l'utilisateur (`user_id`), rôle, ou identifiant de clé API / service batch. *(Ne jamais journaliser le mot de passe en clair, ni un jeton d'authentification ou un numéro de carte bancaire).*

* **Action (`action`) :** verbe métier ou technique explicite (`AUTH_LOGIN_SUCCESS`, `AUTH_LOGIN_FAILED`, `ORDER_EXPORT`, `ROLE_UPDATED`, `RECORD_DELETED`).

* **Ressource cible (`resource`) :** type et identifiant de l'objet concerné (`facture:4829`, `table:membre`, `fichier:export_clients.csv`).

* **Contexte réseau et technique :** adresse IP source (`REMOTE_ADDR`, en prenant garde aux en-têtes `X-Forwarded-For` falsifiables si le reverse proxy n'est pas maîtrisé), `User-Agent`, identifiant de requête / corrélation (`request_id`).

* **Résultat / statut (`status`) :** `SUCCESS`, `DENIED` (refus d'autorisation / 403), `ERROR` (échec technique).

### Prérequis d'identité et d'intégrité des traces

* **Fiabilité de l'identité :** Pour savoir *qui* a agi, l'authentification doit être robuste (mots de passe correctement hachés, MFA/2FA) et les autorisations strictes (principe du moindre privilège). Si plusieurs utilisateurs partagent un compte générique (`admin_commun`), la traçabilité perd sa valeur probante.

* **Intégrité et confidentialité des journaux :** Si un attaquant obtient des droits sur le serveur ou la base, il cherchera souvent à effacer ou modifier ses traces. Il faut donc :

  * restreindre les droits d'écriture/suppression sur les fichiers de logs (uniquement l'utilisateur du service/daemon de journalisation) ;

  * envoyer les journaux vers un collecteur centralisé / système externe dès que possible ;

  * chiffrer les journaux sensibles au repos et lors de leur transfert/archivage, et éventuellement ajouter un mécanisme de scellement/signature ou d'immuabilité (*append-only* / WORM).

## 4. Règles de sécurité pour qu'un journal (fichier texte) soit recevable comme preuve

Pour qu'un fichier texte de journalisation ait une forte valeur probante (en audit, contrôle ou procédure), il ne suffit pas d'enregistrer l'événement : il faut pouvoir prouver que le journal **n'a pas été modifié, tronqué, réordonné ou falsifié a posteriori**, et que **l'horodatage et l'origine sont fiables**.

### 4.1. Les principales règles et solutions complémentaires

1. **Chaînage cryptographique ligne à ligne (*Hash Chain* / HMAC) :**  Plutôt que de hacher *tout* le fichier à chaque ligne (ce qui deviendrait lent et coûteux quand le fichier grossit), chaque ligne intègre l'empreinte de la ligne précédente (`prev_hash`) et produit sa propre empreinte (`entry_hash`). Si quelqu'un modifie ou supprime une ligne au milieu du fichier, la chaîne est rompue à partir de cette ligne lors de la vérification. Utiliser `hash_hmac()` avec une clé secrète stockée hors du fichier empêche en plus un attaquant qui a lu le fichier de recalculer une chaîne valide.

2. **Signature cryptographique (clé privée / certificat) ou scellement périodique :** Un HMAC prouve l'intégrité à quiconque possède la clé secrète partagée (souvent le serveur lui-même). Pour une preuve opposable à un tiers ou en cas de compromission du serveur applicatif, on peut **signer** périodiquement le hash d'un lot/fichier de logs avec une clé privée asymétrique (`openssl_sign()`), ou déporter le hachage/scellement vers un serveur tiers isolé / service d'horodatage qualifié.

3. **Synchronisation horaire fiable (NTP) :** Des logs mal horodatés perdent leur cohérence chronologique (notamment pour corréler des événements entre plusieurs serveurs ou avec des logs système/réseau). Les serveurs doivent être synchronisés via **NTP** et journaliser en **UTC**.

4. **Séparation des droits, déportation (syslog / SIEM) et stockage WORM/immuable :** Un attaquant qui compromet le compte PHP ou web ne doit pas pouvoir modifier librement l'historique passé :

   * envoyer les logs vers un serveur distant dédié à la journalisation ;

   * utiliser des permissions strictes (`0640` ou `0600` selon l'architecture), un compte dédié et, au niveau système/stockage, des attributs d'ajout uniquement (*append-only*) ou un stockage **WORM** (*Write Once, Read Many*) pour les archives ;

   * **limiter le stockage de données personnelles** au strict nécessaire dans les logs et respecter les durées de conservation pour rester conforme au RGPD.

### 4.2. Exemple concret en PHP : Journal chaîné par HMAC + vérificateur d'intégrité

Voici une implémentation concrète en PHP qui chaîne chaque ligne de log grâce à `hash_hmac('sha256', ...)` et fournit une méthode de vérification pour détecter toute altération ou suppression de ligne :

```php
<?php

declare(strict_types=1);

final class TamperEvidentLog
{
    private const GENESIS_HASH = 'GENESIS';

    public function __construct(
        private readonly string $logFile,
        private readonly string $hmacKey
    ) {}

    public function append(array $payload): void
    {
        $prevHash = $this->getLastHash();

        $entry = [
            'timestamp' => gmdate('Y-m-d\TH:i:s.v\Z'),
            'payload'   => $payload,
            'prev_hash' => $prevHash,
        ];

        // On calcule le HMAC sur la structure canonique (sans le champ hash lui-même)
        $canonical = json_encode($entry, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        if ($canonical === false) {
            throw new RuntimeException('Impossible d\'encoder l\'entrée de log en JSON.');
        }

        $entry['hash'] = hash_hmac('sha256', $canonical, $this->hmacKey);

        $line = json_encode($entry, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        if ($line === false) {
            throw new RuntimeException('Impossible d\'encoder la ligne finale de log.');
        }

        $fh = fopen($this->logFile, 'ab');
        if ($fh === false) {
            throw new RuntimeException('Impossible d\'ouvrir le fichier de log.');
        }

        try {
            if (!flock($fh, LOCK_EX)) {
                throw new RuntimeException('Impossible d\'acquérir le verrou sur le fichier de log.');
            }
            // Relire le dernier hash sous verrou exclusif pour éviter les conditions de course
            $prevHash = $this->readLastHashFromStream($fh);
            $entry['prev_hash'] = $prevHash;
            $canonical = json_encode($entry, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
            $entry['hash'] = hash_hmac('sha256', (string) $canonical, $this->hmacKey);
            $line = json_encode($entry, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);

            fwrite($fh, $line . PHP_EOL);
            fflush($fh);
            flock($fh, LOCK_UN);
        } finally {
            fclose($fh);
        }
    }

    /**
     * Vérifie l'intégrité de tout le fichier :
     * retourne ['valid' => true] ou indique la première ligne altérée / rompue.
     */
    public function verify(): array
    {
        if (!is_file($this->logFile)) {
            return ['valid' => false, 'line' => 0, 'reason' => 'Fichier introuvable'];
        }

        $expectedPrevHash = self::GENESIS_HASH;
        $lineNumber = 0;

        $fh = fopen($this->logFile, 'rb');
        if ($fh === false) {
            return ['valid' => false, 'line' => 0, 'reason' => 'Lecture impossible'];
        }

        try {
            while (($rawLine = fgets($fh)) !== false) {
                $lineNumber++;
                $trimmed = trim($rawLine);
                if ($trimmed === '') {
                    continue;
                }

                $decoded = json_decode($trimmed, true);
                if (!is_array($decoded) || !isset($decoded['timestamp'], $decoded['payload'], $decoded['prev_hash'], $decoded['hash'])) {
                    return ['valid' => false, 'line' => $lineNumber, 'reason' => 'Format JSON invalide'];
                }

                if (!hash_equals($expectedPrevHash, (string) $decoded['prev_hash'])) {
                    return ['valid' => false, 'line' => $lineNumber, 'reason' => 'Chaînage prev_hash rompu (ligne supprimée ou modifiée avant)'];
                }

                $toCheck = [
                    'timestamp' => $decoded['timestamp'],
                    'payload'   => $decoded['payload'],
                    'prev_hash' => $decoded['prev_hash'],
                ];
                $canonical = json_encode($toCheck, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
                $expectedHash = hash_hmac('sha256', (string) $canonical, $this->hmacKey);

                if (!hash_equals($expectedHash, (string) $decoded['hash'])) {
                    return ['valid' => false, 'line' => $lineNumber, 'reason' => 'Empreinte HMAC invalide (ligne altérée)'];
                }

                $expectedPrevHash = (string) $decoded['hash'];
            }
        } finally {
            fclose($fh);
        }

        return ['valid' => true, 'lines_checked' => $lineNumber];
    }

    private function getLastHash(): string
    {
        if (!is_file($this->logFile)) {
            return self::GENESIS_HASH;
        }
        $fh = fopen($this->logFile, 'rb');
        if ($fh === false) {
            return self::GENESIS_HASH;
        }
        try {
            return $this->readLastHashFromStream($fh);
        } finally {
            fclose($fh);
        }
    }

    private function readLastHashFromStream($fh): string
    {
        rewind($fh);
        $lastValidHash = self::GENESIS_HASH;
        while (($rawLine = fgets($fh)) !== false) {
            $trimmed = trim($rawLine);
            if ($trimmed === '') {
                continue;
            }
            $decoded = json_decode($trimmed, true);
            if (is_array($decoded) && isset($decoded['hash']) && is_string($decoded['hash'])) {
                $lastValidHash = $decoded['hash'];
            }
        }
        return $lastValidHash;
    }
}

// Exemple d'utilisation (la clé doit venir d'une variable d'environnement / coffre-fort)
$secretKey = getenv('LOG_HMAC_KEY') ?: 'cle_de_demo_a_remplacer_par_random_bytes';
$logger = new TamperEvidentLog('/var/log/monapp/preuve_audit.ndjson', $secretKey);

$logger->append([
    'actor_id' => 42,
    'action'   => 'EXPORT_CLIENTS',
    'resource' => 'clients_2026.csv',
    'ip'       => '192.0.2.10',
]);

$resultat = $logger->verify();
var_dump($resultat);
```

### 4.3. Exemple concret en PHP : Signature asymétrique d'un fichier / lot de logs (`openssl_sign`)

Pour sceller un fichier de journalisation (par exemple lors de sa rotation quotidienne avant archivage) avec une clé privée distincte :

```php
<?php

declare(strict_types=1);

function signerFichierLog(string $logFile, string $privateKeyPath, string $passphrase, string $sigFile): void
{
    $privateKeyPem = file_get_contents($privateKeyPath);
    if ($privateKeyPem === false) {
        throw new RuntimeException('Clé privée introuvable.');
    }

    $privateKey = openssl_pkey_get_private($privateKeyPem, $passphrase);
    if ($privateKey === false) {
        throw new RuntimeException('Impossible de charger la clé privée.');
    }

    // On signe l'empreinte SHA-256 du fichier plutôt que de charger tout le fichier en mémoire
    $fileHashBin = hash_file('sha256', $logFile, binary: true);
    if ($fileHashBin === false) {
        throw new RuntimeException('Impossible de calculer l\'empreinte du fichier.');
    }

    $signature = '';
    if (!openssl_sign($fileHashBin, $signature, $privateKey, OPENSSL_ALGO_SHA256)) {
        throw new RuntimeException('Échec de la signature.');
    }

    file_put_contents($sigFile, base64_encode($signature) . PHP_EOL);
}

function verifierSignatureLog(string $logFile, string $publicKeyPath, string $sigFile): bool
{
    $publicKeyPem = file_get_contents($publicKeyPath);
    $sigBase64 = file_get_contents($sigFile);
    if ($publicKeyPem === false || $sigBase64 === false) {
        return false;
    }

    $publicKey = openssl_pkey_get_public($publicKeyPem);
    $signature = base64_decode(trim($sigBase64), strict: true);
    $fileHashBin = hash_file('sha256', $logFile, binary: true);

    if ($publicKey === false || $signature === false || $fileHashBin === false) {
        return false;
    }

    return openssl_verify($fileHashBin, $signature, $publicKey, OPENSSL_ALGO_SHA256) === 1;
}
```

## 5. Formats de logs et exemples concrets de journaux système

### 5.1. Fichiers texte bruts (journaux système et serveur web)

Les fichiers texte sont simples à lire et à parcourir avec des outils standards (`grep`, `awk`, `tail`, `journalctl`).

#### Exemple 1 : Journal d'authentification Linux (`/var/log/auth.log` ou sortie `sshd`)

```
Dec  1 18:12:04 app-prod-01 sshd[1842]: Failed password for invalid user deploy from 198.51.100.42 port 51924 ssh2
Dec  1 18:12:07 app-prod-01 sshd[1842]: Failed password for invalid user deploy from 198.51.100.42 port 51930 ssh2
Dec  1 18:14:19 app-prod-01 sshd[1905]: Accepted publickey for ops_admin from 10.20.1.15 port 44210 ssh2: RSA SHA256:9xK2mP7vL4qR8tN1wZ6yB3cH5jF0dG2sA8eU4iO7pM1
Dec  1 18:15:02 app-prod-01 sudo: ops_admin : TTY=pts/0 ; PWD=/var/log ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx

```

*Lecture développeur :* on voit des tentatives répétées de connexion SSH invalides depuis `198.51.100.42`, puis une connexion authentifiée par clé d'un administrateur suivi d'une élévation `sudo`.

#### Exemple 2 : Journal d'accès HTTP Apache / Nginx (format combiné)

```
203.0.113.77 - - [01/Dec/2026:18:20:11 +0100] "GET /facture.php?id=1042 HTTP/1.1" 403 284 "https://app.exemple.com/mes-factures" "Mozilla/5.0"
203.0.113.77 - - [01/Dec/2026:18:20:12 +0100] "GET /facture.php?id=1043 HTTP/1.1" 403 284 "https://app.exemple.com/mes-factures" "Mozilla/5.0"
203.0.113.77 - - [01/Dec/2026:18:20:12 +0100] "GET /facture.php?id=1044 HTTP/1.1" 403 284 "https://app.exemple.com/mes-factures" "Mozilla/5.0"
10.20.4.88 - jdupont [01/Dec/2026:18:21:05 +0100] "POST /api/v1/commandes HTTP/1.1" 201 512 "-" "AppMobile/2.4.1"

```

*Lecture développeur :* une suite de réponses `403` sur des identifiants incrémentaux (`1042`, `1043`, `1044`) depuis une même IP est un signal typique de tentative d'énumération / IDOR.

### 5.2. Formats structurés : JSON, CSV, XML

Pour les applications modernes, les **logs structurés (notamment JSON Lines / NDJSON : un objet JSON par ligne)** sont souvent préférables au texte libre : chaque champ est typé et directement exploitable par un script, un SIEM ou un moteur d'indexation (`jq`, Elastic/OpenSearch, Loki, Datadog).

#### Exemple de log applicatif au format JSON (une ligne par événement)

```
{"timestamp":"2026-12-01T18:25:40.112Z","level":"WARN","request_id":"req_8f92a1c4","actor":{"id":412,"role":"USER"},"action":"PASSWORD_CHANGE_FAILED","resource":"user:412","ip":"192.0.2.55","status":"DENIED","details":{"reason":"CURRENT_PASSWORD_MISMATCH"}}
{"timestamp":"2026-12-01T18:26:03.890Z","level":"INFO","request_id":"req_3d71e09b","actor":{"id":19,"role":"ADMIN"},"action":"USER_ROLE_UPDATED","resource":"user:412","ip":"10.20.1.15","status":"SUCCESS","details":{"before":"USER","after":"SUPPORT"}}

```

*(Les formats **CSV** ou **XML** existent aussi pour des exports ponctuels ou des échanges avec des outils legacy, mais le CSV gère moins naturellement les structures imbriquées et les caractères spéciaux).*

### 5.3. Stockage en base de données relationnelle (et trace SQL)

Enregistrer les événements d'audit dans une table relationnelle dédiée permet de faire des recherches filtrées (`WHERE actor_id = ... AND created_at >= ...`) ou de croiser avec des données métier.

* **Bonnes pratiques développeur :**

  * indexer les colonnes de filtrage (`created_at`, `actor_id`, `action`, `resource_type`) ;

  * **ne pas** utiliser la même connexion applicative trop permissive si l'on veut éviter qu'une faille applicative efface la table d'audit (ou privilégier un flux append-only / séparé) ;

  * attention au volume : une table de logs sans partitionnement ou purge/archivage peut grossir très vite et dégrader les performances.

#### Exemple : Journal des requêtes lentes / d'erreurs côté base (style slow/error log)

```
# Time: 2026-12-01T18:30:02.451902Z
# User@Host: app_user[app_user] @ 10.20.3.12 [10.20.3.12]
# Query_time: 2.841209  Lock_time: 0.000112 Rows_sent: 150000  Rows_examined: 4200000
SET timestamp=1796149802;
SELECT id, email FROM membre WHERE statut = 'ACTIF';

```

### 5.4. Formats binaires ou propriétaires

Certains systèmes ou outils (ex. : journaux binaires systemd `journald`, formats propriétaires de pare-feux ou de SGBD) utilisent des formats binaires pour gagner en place ou optimiser l'écriture/lecture. Pour les inspecter ou les intégrer dans un pipeline, le développeur utilise les outils ou API fournis par le système (par exemple `journalctl -o json` pour exporter en JSON).

## 6. Implémentation côté développeur (Exemples concrets)

### 6.1. Journalisation structurée en PHP (fichier JSON sécurisé)

Voici un exemple minimal orienté développeur pour écrire des événements d'audit propres, sans données sensibles, dans un fichier situé **hors de la racine publique du site web** :

```php
<?php

declare(strict_types=1);

final class AuditLogger
{
    private string $logFile;

    public function __construct(string $logFile = '/var/log/monapp/audit.ndjson')
    {
        $this->logFile = $logFile;
    }

    public function log(
        string $action,
        string $status,
        ?int $actorId,
        string $resource,
        array $context = []
    ): void {
        // Ne jamais enregistrer de champs sensibles même si passés par erreur
        unset($context['password'], $context['passwd'], $context['token'], $context['secret']);

        $event = [
            'timestamp'  => gmdate('Y-m-d\TH:i:s.v\Z'),
            'request_id' => $_SERVER['HTTP_X_REQUEST_ID'] ?? bin2hex(random_bytes(8)),
            'actor_id'   => $actorId,
            'action'     => $action,
            'status'     => $status,
            'resource'   => $resource,
            'ip'         => $_SERVER['REMOTE_ADDR'] ?? 'unknown',
            'user_agent' => $_SERVER['HTTP_USER_AGENT'] ?? 'unknown',
            'context'    => $context,
        ];

        $line = json_encode($event, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        if ($line === false) {
            return;
        }

        // FILE_APPEND + LOCK_EX pour limiter les écritures concurrentes corrompues
        @file_put_contents($this->logFile, $line . PHP_EOL, FILE_APPEND | LOCK_EX);
    }
}

// Exemple d'utilisation dans un contrôleur de connexion
$audit = new AuditLogger();
$audit->log(
    action: 'AUTH_LOGIN',
    status: 'FAILED',
    actorId: null,
    resource: 'auth_session',
    context: ['login_attempt' => 'j.dupont@exemple.com']
);
```

### 6.2. Traçabilité en base de données (Table + Trigger SQL)

Dans certains cas (ex. : surveiller toute modification directe d'une colonne sensible en base, même hors d'une route PHP), un *trigger* peut enregistrer l'ancienne et la nouvelle valeur dans une table d'audit dédiée :

```sql
CREATE TABLE audit_membre (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    occurred_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    db_user VARCHAR(128) NOT NULL,
    operation ENUM('INSERT', 'UPDATE', 'DELETE') NOT NULL,
    membre_id INT NOT NULL,
    old_email VARCHAR(255) NULL,
    new_email VARCHAR(255) NULL,
    INDEX idx_audit_membre_time (occurred_at),
    INDEX idx_audit_membre_target (membre_id)
);

DELIMITER //
CREATE TRIGGER trg_membre_after_update
AFTER UPDATE ON membre
FOR EACH ROW
BEGIN
    IF NOT (OLD.email <=> NEW.email) THEN
        INSERT INTO audit_membre (db_user, operation, membre_id, old_email, new_email)
        VALUES (CURRENT_USER(), 'UPDATE', NEW.id, OLD.email, NEW.email);
    END IF;
END//
DELIMITER ;
```

*(Rappel : un trigger enregistre l'utilisateur SQL de connexion, pas forcément l'utilisateur applicatif final ; l'application reste donc indispensable pour tracer l'identité métier).*

## 7. Sauvegarde, rotation et archivage des logs

### Cycle de vie des journaux

1. **Production et rotation (*logrotate*) :** Les fichiers actifs sont tournés régulièrement (par exemple chaque jour ou lorsqu'ils atteignent une taille définie) afin d'éviter un fichier unique gigantesque et difficile à traiter.

2. **Conservation active (sauvegardes quotidiennes) :** Pendant la période de conservation active (qui varie selon les textes applicables et les besoins d'investigation, souvent de quelques mois à plusieurs années selon le contexte), des **sauvegardes quotidiennes** sont effectuées pour protéger les logs contre la perte ou l'altération.

3. **Archivage à froid :** Une fois les données sorties de la fenêtre de consultation courante, elles sont **compressées** (ex. : `.tar.zst` ou `.gz`), **chiffrées** et transférées vers un stockage d'archive plus économique et sécurisé.

   * Bien que chaque journée puisse contenir des logs atteignant l'échéance de passage en archive, l'archivage est **généralement réalisé mensuellement** (sauf obligation légale ou contrainte de volume imposant une fréquence plus rapprochée).

1. **Purge en fin de cycle :** À l'expiration de la durée légale de conservation, les archives sont supprimées selon une procédure définie (la conservation indéfinie de logs contenant des données personnelles étant contraire au principe de limitation de conservation du RGPD).