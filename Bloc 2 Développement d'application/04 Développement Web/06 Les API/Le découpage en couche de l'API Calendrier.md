Une bonne architecture en couches repose sur une règle d'or : **une couche ne parle jamais à une couche inférieure en sautant un niveau, et une couche inférieure ne sait jamais qu'elle est dans une API HTTP.**

Voici le contrat précis, les responsabilités et les interdictions absolues pour chacune de tes 4 couches.

## Vue d'ensemble des responsabilités

| **Couche**              | **Fichier(s)**         | **Rôle unique (en une phrase)**                                                      | **Ce qu'elle manipule**                          |
| ----------------------- | ---------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------ |
| **1. Front-Controller** | `index.php`            | Gérer l'infrastructure HTTP, la sécurité, le routage et le filet de sécurité global. | URI, entêtes HTTP, Token, Exceptions globales    |
| **2. Contrôleur**       | `CalendrierControleur` | Faire le pont entre la requête HTTP ciblée et le Service, puis renvoyer le succès.   | `RequeteHTTP`, appels au Service, `ReponseHTTP`  |
| **3. Service (Métier)** | `CalendrierService`    | Appliquer les règles de gestion, valider les données et orchestrer les opérations.   | Tableaux associatifs, `Validation`, `ErreurHTTP` |
| **4. Repository (SQL)** | `CalendrierSql`        | Exécuter les requêtes en base de données et formater les données pour SQL.           | PDO, requêtes SQL, types PHP/SQL                 |

## Les règles strictes par couche

### 1. Le Front-Controller (`index.php`) — _Le videur et aiguilleur_

Il est la porte d'entrée unique. Il protège l'application avant même qu'un contrôleur ne soit instancié, et il rattrape tout ce qui échoue à la sortie.

- **Ce qu'il DOIT faire :**
    
    - Gérer les entêtes CORS et les requêtes `OPTIONS`.
        
    - Analyser l'URI et vérifier la syntaxe de la route (`404` si l'URL ne correspond à rien).
        
    - Vérifier la méthode HTTP autorisée pour cette route (`405`).
        
    - Vérifier l'authentification (`401` si le token Bearer est absent ou invalide).
        
    - **Englober l'appel aux contrôleurs dans un `try / catch` global** (`ErreurHTTP` -> `sendErreurs`, `Throwable` -> `sendCatchError`).

- **Ce qu'il peut éventuellement faire  :**
    
    - vérifier que le corps de la requête n'est pas vide (`empty($data)` -> `400`), sans analyser les champs ni appliquer de règles métier.
        

- **Ce qui lui est STRICTEMENT INTERDIT :**
    
    - valider le contenu métier du JSON.
        
    - Contenir des règles métier (ex: vérifier si une date est passée ou si un ID existe en base).
        
    - Exécuter du SQL.
        

### 2. Le Contrôleur (`CalendrierControleur`) — _Le traducteur HTTP_

Il est très fin ("Thin Controller"). Il ne réfléchit pas : il extrait ce dont le service a besoin depuis la requête HTTP, appelle le service, et emballe le résultat dans une réponse HTTP de succès.

- **Ce qu'il DOIT faire :**
    
    - Extraire les données de la requête (`RequeteHTTP::getData()`).
        
    - Appeler la méthode correspondante de `CalendrierService`.
        
    - Envoyer la réponse HTTP en cas de succès (`ReponseHTTP::send($reponse, 200)` ou `201`).

- **Ce qui est fortement déconseillé :**
    
    - Contenir des blocs `try / catch` (c'est `index.php` qui s'en charge).
        

- **Ce qui lui est STRICTEMENT INTERDIT :**
    
    - Valider le fond des données (regex, longueur, champs obligatoires).
        
    - Connaître l'existence de la base de données ou de `CalendrierSql`.
        

### 3. Le Service (`CalendrierService`) — _Le cerveau métier_

C'est le cœur de l'application. Il doit être **100 % indépendant du protocole HTTP** : on pourrait l'appeler depuis un script en ligne de commande (cron) ou un test unitaire sans qu'il ait besoin d'un serveur web.

- **Ce qu'il DOIT faire :**
    
    - Valider l'intégrité et les règles métier des données (`Validation::valider(...)`).
        
    - Vérifier les contraintes métier liées aux données (ex: l'épreuve existe-t-elle avant modification/suppression ? Le numéro FFA est-il déjà pris ?).
        
    - Orchestrer les appels à `CalendrierSql`.
        
    - **Signaler les anomalies en levant des exceptions** (`throw new ErreurHTTP(...)` avec le statut logique `404`, `409`, `422`).
        
- **Ce qui lui est STRICTEMENT INTERDIT :**
    
    - Utiliser `RequeteHTTP`, `ReponseHTTP`, `$_SERVER`, `header()` ou `exit`.
        
    - Attraper les exceptions (`try / catch`) pour envoyer une réponse : il les laisse remonter jusqu'à `index.php`.
        
    - Écrire des requêtes SQL en dur.
        

### 4. Le Repository (`CalendrierSql`) — _Le magasinier_

Il ne discute qu'avec MySQL/MariaDB. Il ne sait pas pourquoi on lui demande d'insérer ou de supprimer une ligne, il l'exécute proprement.

- **Ce qu'il DOIT faire :**
    
    - Préparer et exécuter les requêtes SQL (`PDO`).
        
    - Normaliser les données juste avant l'écriture SQL (ex: `mb_strtoupper()` sur la ville, cast `(int)` sur un booléen, valeur par défaut `''`).
        
    - Retourner des données brutes (tableaux associatifs, booléens pour `exists()`, `void` pour les écritures).
        
- **Ce qui lui est STRICTEMENT INTERDIT :**
    
    - Lever des `ErreurHTTP` (il laisse remonter les `PDOException` brutes).
        
    - Faire de la validation métier (vérifier un format d'email ou une regex).
        
    - Appeler le Service ou le Contrôleur.
        

Il serait possible de réaliser la normalisation directement sur le serveur MySQL en mettant en place des triggers, par exemple pour la ville : `SET NEW.ville = UCASE(NEW.ville)`.

Cependant, cette solution est une mauvaise idée pour les raisons suivantes :

- **Masquage des règles métier et de formatage :** la logique de transformation se retrouve cachée dans la base de données au lieu d'être visible dans le code PHP. Cela complique la lecture, le débogage et la maintenance, surtout si la base est recréée ou rejouée ailleurs sans les triggers.
    
- **Mauvaise gestion de la casse et des caractères spéciaux :** selon le jeu de caractères (_charset_) et la _collation_ de la colonne ou de la connexion, les fonctions SQL comme `UCASE()` ou `LCASE()` ne gèrent pas toujours les accents, caractères spéciaux ou ligatures aussi proprement et de façon aussi prévisible que `mb_strtoupper()` / `mb_strtolower()` en PHP.
    
- **Gestion limitée des autres types de données :** les triggers SQL gèrent mal ou de façon rigide les casts, valeurs par défaut dynamiques ou nettoyages de chaînes complexes, alors que PHP permet d'harmoniser facilement les types et formats avant l'exécution.
    
- **Portabilité et changement de SGBD plus délicats :** lier la normalisation à la syntaxe et aux comportements spécifiques de MySQL rend une éventuelle migration vers un autre serveur SQL (comme PostgreSQL, SQLite ou SQL Server) ou l'exécution de tests isolés plus contraignante.

En résumé : **MySQL protège l'intégrité des données**, tandis que **le Repository prépare proprement les paramètres** afin que la requête SQL reste explicite et sans ambiguïté. 

Rappel sur l'utilisation d'un trigger de type before :
Les triggers `BEFORE` sont utiles pour alimenter automatiquement des champs calculés ou dérivés d'autres colonnes, vérifier des règles d'intégrité portant sur plusieurs champs (quand une simple contrainte `CHECK` ne suffit pas), protéger certains champs contre la modification, ou encore bloquer la modification ou la suppression de lignes selon leur état.

## Résumé du flux de décision (Qui lève quelle erreur ?)


- **401 / 405** (Sécurité & Protocole) $\rightarrow$ **`index.php`**
    
- **404 de route** (URL mal formée, ex: `/abc` au lieu de `/123456`) $\rightarrow$ **`index.php`**
    
- **400** (Corps JSON vide ou illisible sur `POST`/`PATCH`) $\rightarrow$ **`index.php`** 
    
- **404 métier** (L'ID `123456` est bien formé, mais absent de la base) $\rightarrow$ **`CalendrierService`** (`throw new ErreurHTTP(404, ...)`)
    
- **409 / 422** (Conflit d'ID existant ou champ invalide) $\rightarrow$ **`CalendrierService`** (`throw new ErreurHTTP(...)`)
    
- **500** (Crash SQL, bug PHP) $\rightarrow$ Levée par **`CalendrierSql` / PHP**, attrapée par **`index.php`** (`Throwable`).