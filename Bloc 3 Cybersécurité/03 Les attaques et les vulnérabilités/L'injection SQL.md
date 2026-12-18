## 1. Présentation générale

L'**injection SQL** (_SQL Injection_ ou **SQLi**) est une vulnérabilité critique appartenant à la catégorie **OWASP A03 : Injection**. Elle survient lorsqu'une application construit dynamiquement des requêtes SQL par concaténation de chaînes de caractères contenant des entrées utilisateur non validées ou mal filtrées.

L'attaquant parvient alors à détourner la logique initiale de la requête pour injecter ses propres commandes SQL, lui permettant de :

- Contourner les mécanismes d'authentification ;
- Lire, modifier ou supprimer des données confidentielles ;
- Exfiltrer la structure complète de la base de données (`information_schema`) ;
- Dans certains cas critiques, exécuter des commandes sur le système d'exploitation du serveur.

Il y a injection SQL lorsqu'un attaquant **glisse du code SQL dans une donnée fournie à une application** (un champ de formulaire, un paramètre d'URL, un identifiant, un en-tête...) et que le logiciel intègre cette donnée telle quelle dans une requête envoyée à la base de données. L'attaquant détourne donc la requête prévue par le programme.

Si l'attaquant a déjà pénétré le système ou obtenu un accès direct au serveur / au client SQL (par exemple après un vol de mot de passe, l'exploitation d'une autre faille ou l'installation d'une porte dérobée) et qu'il tape sa requête lui-même :

- **Ce n'est plus une injection :** il n'a pas besoin de « piéger » une requête applicative pour y glisser du SQL ; il exécute directement des instructions sur le système de gestion de base de données (SGBD).
    
- **On parle plutôt d'accès non autorisé, de compromission de compte ou d'abus de privilèges** (et, sur le plan pénal, d'accès/maintien frauduleux et d'atteinte aux données au titre des articles 323-1 et 323-3 du Code pénal).
    

En résumé : **l'injection SQL est une faille d'interprétation d'entrée dans une requête applicative**, alors que **saisir directement une requête après intrusion relève de l'exploitation d'un accès ou de privilèges déjà obtenus**.

## 2. Scénarios et typologies d'attaques

### 2.1. Injection SQL classique (Contournement d'authentification)

Sur un formulaire de connexion, l'attaquant saisit dans le champ `username` la charge utile (_payload_) suivante :

```
' OR 1=1 -- 
```

_(ou `' OR 1 #` selon le SGBD)_

**Code PHP vulnérable :**

```
$sql = "SELECT * FROM users WHERE username = '$user' AND password = '$pass';";
```

**Requête SQL réellement exécutée :**

```
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = 'pass';
```

**Analyse :**

- L'apostrophe `'` ferme prématurément la chaîne de caractères du nom d'utilisateur.
- `OR 1=1` ajoute une condition toujours vraie.
- Le séquence `--` (ou `#`) transforme tout le reste de la requête (y compris la vérification du mot de passe) en commentaire SQL.
- La requête retourne tous les enregistrements de la table `users`, connectant généralement l'attaquant sur le premier compte de la table (souvent l'administrateur).

### 2.2. Injection de requêtes empilées (Destruction de données / _Stacked Queries_)

Sur un formulaire d'ajout d'étudiant, l'attaquant saisit dans le champ `name` :

```sql
Robert'); DROP TABLE Etudiant; -- 
```

**Code PHP vulnérable :**

```php
$sql = "INSERT INTO Etudiant (nom) VALUES ('" . $name . "');";
```

**Requête SQL réellement exécutée :**

```sql
INSERT INTO Etudiant (nom) VALUES ('Robert'); DROP TABLE Etudiant; -- ');
```

**Analyse :**

- Le point-virgule `;` termine la première instruction `INSERT`.
    
- L'attaquant enchaîne une seconde instruction destructive `DROP TABLE Etudiant;`.
    
- Si le pilote de base de données autorise les requêtes multiples (_stacked queries_) et que le compte SQL dispose des privilèges suffisants, la table `Etudiant` est supprimée (sauf blocage par une contrainte de clé étrangère).

### 2.3. Injection basée sur l'opérateur `UNION` (Exfiltration de données)

L'opérateur SQL `UNION` permet de fusionner les résultats de deux requêtes `SELECT` distinctes, à condition qu'elles comportent le **même nombre de colonnes** et des types compatibles.

Sur une page de recherche d'un salarié via son identifiant (`id`), l'attaquant saisit :

```sql
1 UNION SELECT username, password FROM user -- 
```

**Code PHP vulnérable :**

```php
$sql = "SELECT name, email FROM salarie WHERE id = $id;";
```

**Requête SQL réellement exécutée :**

```
SELECT name, email FROM salarie WHERE id = 1 UNION SELECT username, password FROM user -- ;
```

**Analyse :**

- La première requête renvoie 2 colonnes (`name`, `email`). L'attaquant aligne sa requête sur 2 colonnes (`username`, `password`).
    
- Les identifiants et mots de passe de la table `user` s'affichent directement à l'écran à la place ou à la suite des coordonnées du salarié (sauf si l'application vérifie strictement qu'une seule ligne est retournée).
    

### 2.4. Injection SQL aveugle basée sur le temps (_Time-Based Blind SQLi_)

Lorsque l'application n'affiche ni données ni messages d'erreur SQL, l'attaquant peut déduire des informations **bit par bit** en observant le **temps de réponse du serveur**.

Pour vérifier si l'utilisateur `admin` existe, l'attaquant saisit dans le champ `username` :

```
admin' AND IF(1=1, SLEEP(5), 0); -- 
```

**Code PHP vulnérable :**

```
$sql = "SELECT * FROM users WHERE username = '$user';";
```

**Requête SQL réellement exécutée :**

```
SELECT * FROM users WHERE username = 'admin' AND IF(1=1, SLEEP(5), 0); -- ';
```

**Analyse :**

- Si l'utilisateur `admin` existe, la base de données exécute `SLEEP(5)` et met exactement **5 secondes** à répondre.
    
- Si la réponse est immédiate, l'utilisateur n'existe pas. En combinant `SLEEP()` avec `SUBSTRING()` et `ASCII()`, un script automatisé (comme _sqlmap_) peut reconstituer toute la base de données caractère par caractère.
    

### 2.5. Analyse de charges utiles avancées (Obfuscation et sondes automatisées)

#### Cas A : Obfuscation et extraction de métadonnées via `information_schema`

Considérons la charge utile suivante observée dans les journaux d'un serveur web :

```
/**//**/sElEcT 1 /**//**/fRoM(/**//**/sElEcT count(*),/**//**/cOnCaT((/**//**/sElEcT (/**//**/sElEcT /**//**/uNhEx(/**//**/hEx(/**//**/cOnCaT(0x7e,0x413936313543373834333044,0x7e)))) /**//**/fRoM information_schema./**//**/tAbLeS /**//**/lImIt 0,1),floor(rand(0)*2))x /**//**/fRoM information_schema./**//**/tAbLeS group by x)a)
```

**Décryptage technique :**

- **Contournement de filtres (WAF) :** L'attaquant alterne majuscules et minuscules (`sElEcT`, `fRoM`) et insère des commentaires vides (`/**/`) à la place des espaces pour tromper les règles de détection naïves.
    
- **Énumération de la structure :** La requête interroge `information_schema.tables`, qui répertorie l'ensemble des tables de la base de données, en utilisant `LIMIT 0,1` pour les extraire une par une.
    
- **Encodage hexadécimal (`HEX` / `UNHEX`) :** Permet de masquer les caractères spéciaux et d'encadrer le résultat avec des délimiteurs (`0x7e` correspond au caractère `~` en ASCII, `0x413936313543373834333044` correspond à la chaîne `A9615C78430D`).
    
- **Technique d'extraction par erreur (`Error-Based` via `FLOOR(RAND(0)*2)` + `GROUP BY`) :** Cette construction provoque volontairement une erreur MySQL de type _Duplicate entry '~nom_de_la_table~1' for key 'group_key'_, forçant le SGBD à divulguer le nom de la table directement dans le message d'erreur.
    

#### Cas B : Sonde hybride SQLi + XSS dans une URL

Considérons la requête HTTP suivante interceptée dans les logs Apache/Nginx :

```
/affichercourse.php?id=%27nvOpzp;%20AND%201=1%20OR%20(%3C%27%22%3EiKO)),
```

Après décodage URL (`urldecode()`), le paramètre `id` vaut :

```
id='nvOpzp; AND 1=1 OR (<'"iKO)),
```

**Code PHP vulnérable :**

```
$id = $_GET['id'];
$sql = "SELECT * FROM courses WHERE id = '$id'";
```

**Requête SQL générée :**

```
SELECT * FROM courses WHERE id = ''nvOpzp; AND 1=1 OR (<'"iKO)),'
```

**Décryptage de l'intention de l'attaquant :** Cette sonde (typique des scanners de vulnérabilités automatisés) teste simultanément deux failles distinctes :

1. **Détection d'injection SQL :**
    
    - `'` tente de fermer prématurément la chaîne SQL.
        
    - `;` tente d'enchaîner une seconde requête.
        
    - `AND 1=1 OR (...)` teste l'interprétation logique.
        
    - La syntaxe volontairement invalide vise à déclencher une erreur SQL explicite pour confirmer que le paramètre `id` n'est pas protégé.
        
2. **Détection de faille XSS (**_**Cross-Site Scripting**_**) :**
    
    - La séquence `(<'"iKO))` regroupe les caractères critiques HTML/JS (`<`, `>`, `'`, `"`).
        
    - Si la page affiche le paramètre sans échappement (ex. : `echo $_GET['id'];`), l'attaquant repère immédiatement que l'application est également vulnérable à une injection de code JavaScript dans le DOM.
        

## 3. Moyens de protection et bonnes pratiques

### 3.1. Utiliser systématiquement les requêtes préparées (Défense principale)

Les **requêtes préparées** (avec `PDO` ou `MySQLi`) séparent strictement la structure de la requête SQL des données transmises. Le moteur SQL compile d'abord la requête, puis insère les paramètres comme de simples valeurs littérales : **aucun caractère saisi par l'utilisateur ne peut être interprété comme une instruction SQL**.

```
<?php
// 1. Écriture de la requête avec des marqueurs nommés
$sql = "SELECT id, username, password FROM user WHERE username = :username";

// 2. Préparation de la requête par le SGBD
$curseur = $pdo->prepare($sql);

// 3. Liaison typée des paramètres
$curseur->bindValue(':username', $username, PDO::PARAM_STR);

// 4. Exécution sécurisée
$curseur->execute();

// 5. Récupération du résultat
$utilisateur = $curseur->fetch(PDO::FETCH_ASSOC);
```

_(Note : La vérification du mot de passe s'effectue ensuite en PHP via `password_verify()`, et non dans la clause `WHERE` SQL)._

### 3.2. Valider et filtrer les entrées et sorties

La validation des données constitue une défense en profondeur complémentaire aux requêtes préparées :

- **Côté client (Ergonomie et premier filtre) :**
    
    - Utiliser les attributs HTML5 (`type="email"`, `pattern`, `min`, `max`, `minlength`, `maxlength`, `required`).
        
    - Assainir le HTML riche côté navigateur avec une bibliothèque dédiée comme **DOMPurify** avant insertion dans le DOM.
        
    - _Rappel : Les contrôles côté client sont facilement contournables et ne remplacent jamais la validation serveur._
        
- **Côté serveur (Contrôle strict) :**
    
    - Valider le format et le type des données avec `filter_input()` et `filter_var()` (ex. : `FILTER_VALIDATE_INT`, `FILTER_VALIDATE_EMAIL`).
        
    - Nettoyer les espaces superflus avec `trim()` et valider les formats spécifiques via des expressions régulières (`preg_match()`).
        
    - **Protection XSS à l'affichage :** Échapper systématiquement toute donnée affichée dans une page HTML avec `htmlspecialchars($donnee, ENT_QUOTES, 'UTF-8')`.
        

### 3.3. Masquer les messages d'erreur techniques en production

Les messages d'erreur SQL détaillés fournissent aux attaquants des indices précieux (nom du SGBD, nom des tables et des colonnes, structure des requêtes). Ils doivent être désactivés en production et consignés uniquement dans des fichiers journaux internes.

- **Dans le fichier `php.ini` :**
    
    ```
    display_errors = Off
    log_errors = On
    error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT
    ```
    
- **Dans le code PHP (en amorçage de l'application) :**
    
    ```
    ini_set('display_errors', '0');
    error_reporting(E_ALL & ~E_DEPRECATED & ~E_STRICT);
    ```
    
- **Configuration du serveur web Apache (`.htaccess` ou VirtualHost) :**
    
    ```
    ErrorDocument 400 /error.html
    ErrorDocument 401 /error.html
    ErrorDocument 403 /error.html
    ErrorDocument 404 /error.html
    ErrorDocument 500 /error.html
    ```
    

### 3.4. Mesures d'architecture et de gouvernance complémentaires

- **Principe du moindre privilège SQL :** L'utilisateur SQL utilisé par l'application web ne doit disposer que des droits strictement nécessaires (`SELECT`, `INSERT`, `UPDATE`, `DELETE` sur les tables applicatives). Il ne doit **jamais** se connecter en `root` ni posséder les droits `DROP`, `ALTER`, `GRANT` ou `FILE`.
    
- **Surveillance et détection :** Analyser régulièrement les journaux d'erreurs et déployer un pare-feu applicatif (**WAF**) pour détecter et bloquer automatiquement les motifs d'injection connus.
    
- **Maintien en condition de sécurité :** Appliquer régulièrement les mises à jour de sécurité sur PHP, le serveur web et le SGBD.