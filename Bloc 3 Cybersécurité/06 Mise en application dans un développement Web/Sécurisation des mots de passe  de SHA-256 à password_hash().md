

## 1. Contexte et fonctionnement actuel (Existant)

### Initialisation du compte

Actuellement,  l'empreinte (hash) utilise l'algorithme de hachage SHA2. L'empreinte est stockée dans la table membre dans le champ password   

```
SET NEW.password = SHA2('0000', 256);
-- Empreinte générée : 9af15b336e6a9619928537df30b2e6a2376569fcf9d7e773eccede65606529a0
```

L'algorithme **SHA-256** génère une empreinte binaire de **256 bits**, soit **32 octets**
### Pourquoi la colonne `password` fait-elle 64 caractères ?

### Vérification lors de la connexion

Lors de l'authentification, la méthode `verifierPassword` de la classe `Membre` compare l'empreinte du mot de passe saisi avec celle enregistrée en base :

```
public static function verifierPassword(int $id, string $password): bool {
    $sql = <<<EOD
        SELECT password FROM membre WHERE id = :id;
EOD;
    $select = new Select();
    $ligne = $select->getRow($sql, ['id' => $id]);
    
    return $ligne && $ligne['password'] === hash('sha256', $password);
}
```

L'avantage historique de **SHA-256** était sa disponibilité native à la fois en SQL (`SHA2()`) et en PHP (`hash()`), permettant d'initialiser le mot de passe dans un _trigger_ et de le vérifier côté applicatif.

## 2. Diagnostic : Pourquoi SHA-256 est une faille critique

> **Alerte de sécurité :** Utiliser **SHA-256** seul pour stocker des mots de passe est une vulnérabilité majeure.

1. **Un algorithme trop rapide :** SHA-256 a été conçu pour vérifier l'intégrité des fichiers le plus rapidement possible. Un processeur graphique (GPU) moderne peut calculer plusieurs **milliards d'empreintes SHA-256 par seconde**. En cas de fuite de la base de données, un attaquant peut retrouver les mots de passe courants par force brute en quelques minutes.
    
2. **L'absence de sel (**_**Salt**_**) :** Sans valeur aléatoire unique ajoutée avant le hachage, deux utilisateurs ayant le même mot de passe produisent **exactement la même empreinte**. Dans notre table `membre`, tous les comptes initialisés à `0000` partagent la même chaîne `9af15b33...`, ce qui expose la base aux attaques par dictionnaire et par tables arc-en-ciel (_rainbow tables_).
    
3. **Faille temporelle :** L'opérateur de comparaison stricte `===` s'arrête dès le premier caractère différent, ce qui peut théoriquement exposer l'application à des attaques par analyse temporelle (_timing attacks_).
    
### La solution retenue : Sel et Poivre

Pour corriger ces failles, nous allons adopter un algorithme dédié aux mots de passe intégrant un **sel** et un **poivre** :

|   |   |   |
|---|---|---|
|**Mécanisme**|**Rôle**|**Stockage**|
|**Sel (**_**Salt**_**)**|Chaîne aléatoire **unique pour chaque utilisateur** ajoutée au mot de passe avant le hachage. Garantit que deux mots de passe identiques donnent deux empreintes différentes.|Stocké en clair dans la base de données (directement intégré dans le hash final).|
|**Poivre (**_**Pepper**_**)**|Valeur secrète **commune à tous les utilisateurs** ajoutée au mot de passe avant le hachage (via `hash_hmac` par exemple). Protège les empreintes même en cas de vol de la base de données.|**Jamais stocké en base de données** (conservé côté serveur dans une variable d'environnement ou un fichier de configuration hors dépôt).|

## 3. Les fonctions PHP `password_hash()` et `password_verify()`

PHP fournit des fonctions natives spécialement conçues pour le hachage sécurisé des mots de passe. Elles se caractérisent par leur **lenteur intentionnelle** (pour freiner la force brute), la **gestion automatique du sel** et leur **évolutivité**.

### Création de l'empreinte : `password_hash()`

La fonction `password_hash()` génère un hash sécurisé en utilisant par défaut l'algorithme **bcrypt** (ou Argon2).

#### Syntaxe

```
string password_hash(string $password, int|string|null $algo, array $options = [])
```

- **`$password`** : Le mot de passe en clair (ou préalablement poivré).
    
- **`$algo`** : L'algorithme à utiliser :
    
    - `PASSWORD_DEFAULT` : Algorithme par défaut de PHP (actuellement _bcrypt_, susceptible d'évoluer dans les futures versions de PHP).
        
    - `PASSWORD_BCRYPT` : Utilise _bcrypt_ (génère toujours une chaîne de **60 caractères**).
        
    - `PASSWORD_ARGON2ID` / `PASSWORD_ARGON2I` : Algorithmes plus récents résistants aux attaques par GPU (génèrent une chaîne d'environ **95 à 120 caractères**).
        
- **`$options`** _(facultatif)_ : Tableau de configuration. Pour _bcrypt_, on peut ajuster le facteur de coût (_cost_, par défaut `10`) : `['cost' => 12]`.
    

#### Anatomie d'une empreinte `bcrypt`

Chaque empreinte générée est auto-suffisante et contient toutes les métadonnées nécessaires à sa future vérification :

```
$2y$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
\__/\/ \____________________/\_____________________________/
 |  |            |                          |
 |  |       Sel (22 car.)            Hash (31 car.)
 |  +-- Coût (Work factor = 10)
 +----- Identifiant de l'algorithme (bcrypt)
```

- **Ce n'est pas du Base64 standard :** Le sel généré par `bcrypt` (`$2y$...`) utilise un alphabet **Base64 modifié** (propre à bcrypt, avec `./A-Za-z0-9` et sans `=`), pas du Base64 classique (`base64_decode()` ne donnera donc pas le sel brut attendu).
    
- **Le sel n'est pas un secret :** Il est justement conçu pour être stocké en clair à côté du hash. Le lire ne donne aucun avantage particulier à l'application.

> **Impact sur la base de données :** La colonne `password` de la table `membre` doit être élargie à **`VARCHAR(255)`** pour accueillir ces empreintes et anticiper les futures évolutions d'algorithmes (recommandation officielle de la documentation PHP).

Dans notre application : nous ne toucherons pas à la taille puisque l'algorithme bcrypt génère une chaine de caractères d'une longueur de 60 caractères 
### Vérification du mot de passe : `password_verify()`

La fonction `password_verify()` permet de vérifier qu'un mot de passe saisi correspond à l'empreinte stockée, tout en étant immunisée contre les attaques temporelles.

#### Syntaxe

```php
bool password_verify(string $password, string $hash)
```

- **`$password`** : Le mot de passe saisi par l'utilisateur.
    
- **`$hash`** : L'empreinte complète extraite de la base de données.
    

La fonction extrait automatiquement l'algorithme, le coût et le sel contenus dans `$hash`, applique le même traitement à `$password` et compare les résultats en temps constant.

Important : Cette fonction fonctionne même si l’algorithme ou le coût change dans PHP, tant que le hash existant contient ces informations.

### Maintien à niveau : `password_needs_rehash()`

La fonction `password_needs_rehash()` vérifie si une empreinte existante correspond toujours à l'algorithme et aux options (coût) recommandés.

```
bool password_needs_rehash(string $hash, int|string|null $algo, array $options = [])
```

Utilisée lors de la connexion de l'utilisateur (juste après un `password_verify()` réussi), elle permet de **recalculer et mettre à jour silencieusement l'empreinte en base de données** si la politique de sécurité évolue (par exemple, passage d'un coût de `10` à `12`, ou migration vers Argon2id), sans jamais obliger l'utilisateur à réinitialiser son mot de passe.


# 4. Pourquoi le poivre est indispensable face aux mots de passe faibles

### Le problème : le sel est visible dans la base volée

Si un attaquant parvient à extraire la table `membre`, il récupère le hash complet — **y compris le sel qui s'y trouve en clair**. Sur un mot de passe complexe, la lenteur de `bcrypt` rend l'attaque par force brute impraticable. En revanche, si un utilisateur a choisi un mot de passe faible (`0000`, `azerty`, `123456`), l'attaquant peut mener une **attaque par dictionnaire** en testant les mots courants un par un avec `password_verify()`.

### Script de démonstration (`demo_crack.php`)

Exécutez ce script en ligne de commande (`php demo_crack.php`) pour comparer la résistance d'une base volée **sans poivre** puis **avec poivre** :

```php
<?php

// Dictionnaire réduit des mots de passe les plus courants utilisé par l'attaquant
$dictionnaire = ['123456', 'password', '0000', 'admin', 'azerty', 'soleil', 'iloveyou'];

// ============================================================================
// PARTIE 1 : BASE DE DONNÉES VOLÉE SANS POIVRE (password_hash seul)
// ============================================================================
$baseVoleeSansPoivre = [
    'alice@ecole.fr'  => password_hash('0000', PASSWORD_BCRYPT, ['cost' => 10]),
    'bob@ecole.fr'    => password_hash('azerty', PASSWORD_BCRYPT, ['cost' => 10]),
    'claire@ecole.fr' => password_hash('S3cur!t3_F0rt3_2026', PASSWORD_BCRYPT, ['cost' => 10]),
];

echo "=== 1. ATTAQUE PAR DICTIONNAIRE (SANS POIVRE) ===\n";
$debut = microtime(true);

foreach ($baseVoleeSansPoivre as$email => $hashVole) {$trouve = false;
    foreach ($dictionnaire as$candidat) {
        // password_verify lit le sel directement dans $hashVole
        if (password_verify($candidat,$hashVole)) {
            echo "[CRACKÉ]  $email -> Mot de passe trouvé : '$candidat'\n";
            $trouve = true;
            break;
        }
    }
    if (!$trouve) {
        echo "[RÉSISTE] $email -> Mot de passe robuste (absent du dictionnaire).\n";
    }
}
echo "Temps écoulé : " . round(microtime(true) - $debut, 3) . " s\n\n";


// ============================================================================
// PARTIE 2 : BASE DE DONNÉES VOLÉE AVEC POIVRE (HMAC + password_hash)
// ============================================================================
// Secret stocké uniquement sur le serveur applicatif (ex: $_ENV['APP_PEPPER'])
define('POIVRE_SERVEUR', 'c8f9a2b7e4d1093847561029384756abcdef1234567890');

/**
 * Pré-hache le mot de passe avec le poivre via HMAC-SHA256 avant bcrypt.
 * Avantage : produit toujours une chaîne de 64 caractères, évitant la troncature
 * silencieuse de bcrypt au-delà de 72 octets.
 */
function hacherMotDePasse(string $password): string {
    $passwordPoivre = hash_hmac('sha256',$password, POIVRE_SERVEUR);
    return password_hash($passwordPoivre, PASSWORD_DEFAULT);
}

$baseVoleeAvecPoivre = [
    'alice@ecole.fr' => hacherMotDePasse('0000'),
    'bob@ecole.fr'   => hacherMotDePasse('azerty'),
];

echo "=== 2. ATTAQUE PAR DICTIONNAIRE (AVEC POIVRE) ===\n";

foreach ($baseVoleeAvecPoivre as$email => $hashVole) {$trouve = false;
    foreach ($dictionnaire as$candidat) {
        // L'attaquant n'a accès qu'à la BDD : il ne connaît pas POIVRE_SERVEUR
        if (password_verify($candidat,$hashVole)) {
            echo "[CRACKÉ]  $email -> Mot de passe trouvé : '$candidat'\n";
            $trouve = true;
            break;
        }
    }
    if (!$trouve) {
        echo "[PROTÉGÉ] $email -> Impossible de valider '$candidat' sans le poivre serveur !\n";
    }
}
```

### Bilan comparatif

| Méthode de stockage            | Mot de passe faible (`0000`, `azerty`)                                        | Mot de passe complexe (`14+ car.`)               |
| ------------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------ |
| **`SHA-256` seul**             | Cassé instantanément (tables arc-en-ciel).                                    | Cassé rapidement par force brute GPU.            |
| **`password_hash()` seul**     | **Cassé en quelques secondes** par dictionnaire (le sel est lu dans le hash). | Résistant (lenteur du coût de calcul).           |
| **`password_hash()` + Poivre** | **Protégé** (l'attaquant ne possède pas le secret stocké sur le serveur web). | Résistant même en cas de compromission complète. |






