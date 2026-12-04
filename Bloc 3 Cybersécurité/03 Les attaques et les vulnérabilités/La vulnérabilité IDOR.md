

# 1. Présentation de la vulnérabilité IDOR

L'**IDOR** (*Insecure Direct Object Reference*, ou *Référence directe non sécurisée à un objet*) est une vulnérabilité critique appartenant à la catégorie **OWASP A01 : Broken Access Control** (Contrôle d'accès défaillant).

Elle se produit lorsqu'une application expose directement un identifiant interne d'objet (identifiant de contrat, numéro de facture, ID client, nom de fichier…) dans une requête HTTP (`GET`, `POST`, en-tête ou cookie) et fait aveuglément confiance à cet identifiant **sans vérifier si l'utilisateur authentifié possède réellement les droits d'accès à la ressource demandée**.

## Mécanisme de l'attaque

Le principe est particulièrement simple à exploiter : un utilisateur légitime accède à sa propre ressource via une URL ou un formulaire, puis modifie ou incrémente séquentiellement le paramètre (à la main dans le navigateur, via `curl` ou un script automatisé).

```http
# L'utilisateur légitime (id_client = 42) consulte son contrat n°1045 :
GET /contrat/afficher.php?id=1045 HTTP/1.1

# L'attaquant incrémente le paramètre pour lire le contrat d'un autre client :
GET /contrat/afficher.php?id=1046 HTTP/1.1
```

## Les deux conditions nécessaires à l'exploitation

Pour qu'une faille IDOR soit exploitable à grande échelle, deux conditions sont généralement réunies :

1. **Un identifiant prédictible :** L'identifiant est séquentiel, incrémental (`1, 2, 3...`) ou facilement devinable, et visible dans les paramètres `GET` ou `POST`.
2. **L'absence de contrôle d'autorisation :** Le serveur vérifie uniquement que l'utilisateur est *connecté* (authentifié), mais pas qu'il est *propriétaire* de la ressource demandée (autorisé).

---

# 2. Impacts potentiels

L'exploitation d'une faille IDOR a des conséquences majeures sur la sécurité des données et la responsabilité de l'organisation :

* **Exfiltration massive de données sensibles :** Un script automatisé peut aspirer l'intégralité d'une table en quelques minutes (scraping séquentiel).
* **Escalade de privilèges horizontale :** Accès aux espaces et données d'autres utilisateurs de même niveau de droits.
* **Vol de documents confidentiels :** Contrats, factures, fiches clients, pièces d'identité, dossiers médicaux.
* **Actions illicites au nom d'un tiers :** Modification d'adresse e-mail, annulation de commande ou suppression de compte via une requête `POST` forgée.
* **Violation grave du RGPD et responsabilité juridique :** Notification obligatoire à la CNIL sous 72 heures, sanctions financières et perte de confiance des clients.

---

# 3. Contre-mesures et bonnes pratiques

Pour éradiquer durablement les failles IDOR, il convient de combiner deux niveaux de défense :

## Niveau 1 : Contrôle d'autorisation systématique (Défense principale)

> **Règle fondamentale :** L'utilisation d'un identifiant complexe (UUID) ne remplace **jamais** la vérification des droits côté serveur. Un UUID peut toujours fuiter (historique de navigateur, logs, partage de lien).

Côté serveur (PHP), il faut systématiquement lier la requête à l'identifiant de l'utilisateur authentifié en session :

```php
// ❌ VULNÉRABLE : Aucune vérification d'appartenance
$stmt = $pdo->prepare('SELECT * FROM contrat WHERE id = :id');
$stmt->execute(['id' => $_GET['id']]);

// ✅ SÉCURISÉ : Vérification stricte de la propriété de la ressource
$stmt = $pdo->prepare('SELECT * FROM contrat WHERE id = :id AND id_client = :id_client');
$stmt->execute([
    'id'        => $idContratBinaire,
    'id_client' => $_SESSION['user_id']
]);
```

## Niveau 2 : Obfuscation des identifiants et surveillance

* **Ne jamais exposer d'identifiant séquentiel (`AUTO_INCREMENT`) en externe.**
* **Utiliser des identifiants opaques et non prédictibles (UUID)** générés aléatoirement (UUIDv4 ou UUID ordonnés).
* **Mettre en place du *Rate-Limiting* et un IDS/WAF :** Limiter le nombre de requêtes par minute et par utilisateur afin de bloquer automatiquement les tentatives d'énumération ou de scan massif.
* **Haute disponibilité (Infrastructure) :** En cas de coupure ou d'isolation d'un serveur applicatif lors d'une attaque ou d'une maintenance, un répartiteur de charge (*load balancer*) bascule automatiquement le trafic vers un nœud sain.

---

# 4. Étude de cas : Migration d'un `INT AUTO_INCREMENT` vers un `UUID` sous MySQL 8+

## Objectifs techniques de la migration

* Remplacer totalement la clé primaire `id` (`INT AUTO_INCREMENT`) par un `UUID` stocké sur **`BINARY(16)`**.
* Conserver exactement le même nom de colonne (`id`) pour ne pas casser la structure des requêtes existantes.
* Préserver toutes les contraintes d'intégrité référentielle (*Foreign Keys*).
* Minimiser les modifications dans le code applicatif PHP.
* S'appuyer sur la fonction native de **MySQL 8+** `UUID_TO_BIN(uuid(), 1)` sans avoir recours à un *trigger*.

> **Pourquoi `BINARY(16)` et le drapeau `1` (`swap_flag`) ?**
> Un UUID au format texte mesure 36 caractères (`VARCHAR(36)`), ce qui alourdit considérablement les index et ralentit les jointures. Le convertir en `BINARY(16)` divise son poids par plus de deux (16 octets). De plus, le paramètre `1` dans `UUID_TO_BIN(uuid(), 1)` réorganise les octets temporels (*byte-swapping*) pour rendre les UUID séquentiels en base de données, préservant ainsi les performances d'insertion de l'index B-Tree de MySQL tout en restant non prédictibles.

---

## Procédure complète de migration SQL

Prenons l'exemple d'une table parente `contrat` liée à une table enfant `paiement` via la clé étrangère `idcontrat`.

## Étape 1 : Ajouter une colonne UUID temporaire sur la table parente

```sql
ALTER TABLE contrat
    ADD COLUMN uuid_tmp BINARY(16) DEFAULT (UUID_TO_BIN(UUID(), 1)) NOT NULL;
```

## Étape 2 : Générer les UUID pour les enregistrements existants

Par sécurité, on s'assure que toutes les lignes déjà présentes disposent bien d'un identifiant unique généré :

```sql
UPDATE contrat
SET uuid_tmp = UUID_TO_BIN(UUID(), 1)
WHERE uuid_tmp IS NULL;
```

## Étape 3 : Préparer et peupler les tables enfants (*Foreign Keys*)

On crée une colonne temporaire sur la table `paiement`, puis on la remplit par correspondance avec l'ancien `id` :

```sql
-- 1. Ajout de la colonne de clé étrangère temporaire
ALTER TABLE paiement
    ADD COLUMN idcontrat_tmp BINARY(16);

-- 2. Peuplement par jointure sur l'ancien identifiant
UPDATE paiement p
JOIN contrat c ON p.idcontrat = c.id
SET p.idcontrat_tmp = c.uuid_tmp;

-- 3. Vérification de l'intégrité (doit impérativement retourner 0)
SELECT COUNT(*) FROM paiement WHERE idcontrat_tmp IS NULL;
```

## Étape 4 : Basculer les clés primaires et étrangères

Une fois la vérification validée, on supprime les anciennes contraintes et colonnes entières pour les remplacer par les colonnes binaires :

```sql
-- 1. Supprimer l'ancienne contrainte de clé étrangère
ALTER TABLE paiement
    DROP FOREIGN KEY fk_paiement_idcontrat;

-- 2. Supprimer l'ancien champ id (INT) et renommer uuid_tmp en id
ALTER TABLE contrat
    DROP COLUMN id,
    CHANGE COLUMN uuid_tmp id BINARY(16) NOT NULL,
    ADD PRIMARY KEY (id);

-- 3. Remplacer la colonne de clé étrangère dans la table enfant
ALTER TABLE paiement
    DROP COLUMN idcontrat,
    CHANGE COLUMN idcontrat_tmp idcontrat BINARY(16) NOT NULL;

-- 4. Recréer la contrainte d'intégrité référentielle
ALTER TABLE paiement
    ADD CONSTRAINT fk_paiement_idcontrat
    FOREIGN KEY (idcontrat) REFERENCES contrat(id)
    ON DELETE CASCADE;
```

*(Note : Si `id` est défini comme `PRIMARY KEY` sur `contrat`, MySQL crée automatiquement un index unique ; si vous n'utilisez pas `PRIMARY KEY`, ajoutez explicitement `ALTER TABLE contrat ADD UNIQUE KEY idx_contrat_id (id);`).*

---

## Exploitation côté PHP (`BIN_TO_UUID` / `UUID_TO_BIN`)

Pour afficher l'UUID lisible dans les URLs ou formulaires et le reconvertir en binaire lors des requêtes SQL, utilisez directement les fonctions natives de MySQL :

```php
// Lecture : convertir le BINARY(16) en chaîne UUID lisible (36 caractères)
$sql = "SELECT BIN_TO_UUID(id, 1) AS id, reference, montant 
        FROM contrat 
        WHERE id_client = :id_client";

// Recherche : convertir l'UUID reçu en paramètre GET vers BINARY(16)
$sql = "SELECT BIN_TO_UUID(id, 1) AS id, reference, montant 
        FROM contrat 
        WHERE id = UUID_TO_BIN(:uuid, 1) 
          AND id_client = :id_client";
```