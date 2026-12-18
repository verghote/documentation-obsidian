## 1. Introduction & Rôle

Une **procédure stockée** (*Stored Procedure*) est un bloc de code SQL enregistré et compilé côté serveur MySQL, invoqué à la demande par son nom.

* **Pourquoi les utiliser ?**
  * Centraliser la logique métier directement dans la base de données.
  * Éviter la duplication des requêtes SQL dans les applications clientes.
  * Renforcer la sécurité en contrôlant précisément ce que les utilisateurs peuvent exécuter.
  * Offrir une **couche d'abstraction** : les applications n'ont pas besoin de connaître le schéma détaillé des tables sous-jacentes.

## 2. Syntaxe & Commandes de Base

### Création et Délimiteur (`DELIMITER`)

Par défaut, MySQL utilise le point-virgule (`;`) pour terminer chaque instruction. Comme le corps d'une procédure (`BEGIN ... END`) contient plusieurs instructions terminées par `;`, on modifie temporairement le délimiteur avec `DELIMITER` afin que le client SQL envoie l'ensemble de la procédure en un seul bloc.

```sql
DELIMITER $$  
CREATE PROCEDURE getClients() 
  BEGIN 
    SELECT nom, prenom FROM client; 
   END 
$$

DELIMITER ;
```


_(Note : certains clients ou IDE gèrent les délimiteurs automatiquement ou via une configuration dédiée.)_

### Administration des procédures

- **Exécuter :** `CALL getClients();`
- **Supprimer :** `DROP PROCEDURE IF EXISTS getClients;` _(obligatoire en MySQL pour modifier le corps ou les paramètres d'une procédure, car `CREATE OR REPLACE PROCEDURE` et `ALTER PROCEDURE` ne permettent pas de réécrire le corps)._
- **Lister les procédures :** `SHOW PROCEDURE STATUS WHERE Db = 'nomBase';`
- **Afficher le code source :** `SHOW CREATE PROCEDURE getClients;`
    

## 3. Les Paramètres (`IN`, `OUT`, `INOUT`)

Une procédure peut recevoir et renvoyer des valeurs via des paramètres typés :

|Sens|Description|Exemple|
|---|---|---|
|**`IN`** (défaut)|Paramètre d'entrée transmis à la procédure (copie locale).|`IN idClient INT`|
|**`OUT`**|Paramètre de sortie renvoyé à l'appelant.|`OUT nomClient VARCHAR(30)`|
|**`INOUT`**|Paramètre passé en entrée, modifié puis renvoyé.|`INOUT compteur INT`|

### Exemple complet avec test d'existence et paramètre `OUT`


```SQL
DELIMITER $$  
CREATE PROCEDURE getNomClient(IN p_id INT, OUT p_nom VARCHAR(30)) 
BEGIN 
   IF EXISTS(SELECT 1 FROM client WHERE id = p_id) THEN 
      SELECT nom INTO p_nom FROM client WHERE id = p_id; 
   ELSE 
       SET p_nom = 'Inexistant'; 
   END IF; 
END 
$$

DELIMITER ;
```

Exécution avec une variable utilisateur :

```SQL
CALL getNomClient(1, @nom);
SELECT @nom; -- Affiche le résultat
```

## 4. Variables Locales & Sécurité (`SQL SECURITY`)

### Variables locales (`DECLARE`)

Déclarées en tête d'un bloc `BEGIN ... END` (après d'éventuels `DECLARE` de handlers/curseurs) :


```SQL
DECLARE nbClients INT DEFAULT 0;
SELECT COUNT(*) INTO nbClients FROM client;
```

### Modes d'exécution et sécurité : `SQL SECURITY DEFINER` vs `SQL SECURITY INVOKER`

Chaque procédure stockée possède une clause **`SQL SECURITY`** qui détermine **avec quels privilèges** les requêtes SQL internes à la procédure sont exécutées :

#### 1. `SQL SECURITY DEFINER` (mode par défaut)

- **Fonctionnement :** La procédure s'exécute avec les droits du compte **`DEFINER`** (par défaut l'utilisateur qui a créé la procédure, souvent `root` ou un compte applicatif privilégié), **quel que soit l'utilisateur ou le rôle qui appelle la procédure**.
    
- **Ce que ça permet :**
    
    - **Masquer les tables aux utilisateurs finaux :** un utilisateur n'a pas de droit `SELECT`, `INSERT` ou `UPDATE` direct sur les tables, mais dispose uniquement du droit `EXECUTE` sur la procédure. La procédure agit alors comme un garde-fou contrôlé.
        
    - **Centraliser des opérations sensibles :** par exemple, mettre à jour une table technique ou d'audit sans exposer la table elle-même.
        
- **Points de vigilance / risques :**
    
    - **Élévation de privilèges :** si la procédure est créée par `root` et que l'appelant a le droit `EXECUTE`, la procédure tourne avec les droits du `DEFINER`. Si elle est mal conçue ou exposée à un rôle trop large (par exemple `GRANT EXECUTE ON base.*`), un utilisateur peut déclencher des actions qu'il ne pourrait pas faire directement.
        
    - **Perte des `GRANT` lors d'un `DROP` :** si vous faites `DROP PROCEDURE` + `CREATE PROCEDURE`, les `GRANT EXECUTE` ciblés sur cette procédure doivent être réappliqués.
        


```SQL
DELIMITER $$  
CREATE PROCEDURE consulterResumeClient(IN p_id INT) SQL SECURITY DEFINER 
BEGIN 
  SELECT id, nom, prenom FROM client WHERE id = p_id; 
END 
$$

DELIMITER ;
```

#### 2. `SQL SECURITY INVOKER`

- **Fonctionnement :** La procédure s'exécute avec les droits de l'utilisateur courant (**l'appelant**), au moment de l'exécution (`CALL`).
    
- **Ce que ça permet :**
    
    - **Respect strict des permissions de l'appelant :** si l'utilisateur qui lance `CALL` n'a pas le privilège nécessaire sur une table (ex. `UPDATE` sur `compte`), MySQL refuse l'exécution avec une erreur de privilèges.
        
    - **Sécuriser les environnements multi-rôles :** même si un rôle dispose d'un accès étendu aux procédures d'un schéma, il ne pourra jamais outrepasser ses propres droits sur les tables.
        
- **Points de vigilance / limites :**
    
    - L'appelant **doit** posséder les droits directs sur les tables/objets manipulés dans la procédure ; on ne peut donc pas s'en servir pour cacher totalement l'accès direct aux tables.
        


```SQL
DELIMITER $$  
CREATE PROCEDURE majSoldeSecurise(IN idCompte INT, IN sens CHAR(1), IN montant DECIMAL(8,2)) 
SQL SECURITY INVOKER 
BEGIN 
    IF sens = 'c' THEN 
        UPDATE compte SET solde = solde + montant WHERE id = idCompte; 
    ELSE 
        UPDATE compte SET solde = solde - montant WHERE id = idCompte; 
    END IF; 
END 
$$

DELIMITER ;
```

#### Comparatif rapide des deux modes

|Critère|`SQL SECURITY DEFINER` (défaut)|`SQL SECURITY INVOKER`|
|---|---|---|
|**Droits utilisés**|Ceux du compte `DEFINER` (créateur / compte défini)|Ceux de l'utilisateur qui exécute `CALL`|
|**Accès aux tables sans droits directs**|**Oui** (via la procédure)|**Non** (l'appelant doit avoir les droits sur les tables)|
|**Risque d'élévation de privilèges**|**Plus élevé** si mal restreint ou si `GRANT` trop large|**Faible** (limité aux droits de l'appelant)|
|**Cas d'usage typique**|Encapsuler l'accès aux tables / API SQL métier|Appliquer les droits propres à chaque utilisateur/rôle|

## 5. Exemples Pratiques & Transactions

### Procédure de mise à jour (ex. : Compte bancaire)

```SQL
DELIMITER $$
CREATE PROCEDURE majSolde(IN idCompte INT, IN sens CHAR(1), IN montant DECIMAL(8,2)) 
SQL SECURITY INVOKER 
BEGIN 
	IF sens = 'c' THEN 
		UPDATE compte SET solde = solde + montant WHERE id = idCompte; 
	ELSE 
		UPDATE compte SET solde = solde - montant WHERE id = idCompte; 
	END IF; 
END 
$$

DELIMITER ;
```

- **Utilisation :** `CALL majSolde(1, 'c', 2000);` (crédit) ou `CALL majSolde(1, 'd', 500);` (débit).
    

### Couplage avec les Transactions

Pour garantir l'atomicité d'un ensemble d'opérations (par exemple un virement débitant un compte et créditant un autre) :

```SQL
START TRANSACTION;
CALL majSolde(1, 'd', 500);
CALL majSolde(2, 'c', 500);
-- Si tout est ok :
COMMIT;
-- En cas d'erreur :
-- ROLLBACK;
```

## 6. Mémento / Synthèse rapide

| Élément / Commande                          | Description                                                                   |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| `CREATE PROCEDURE`                          | Crée une procédure stockée                                                    |
| `CALL`                                      | Exécute une procédure                                                         |
| `DROP PROCEDURE IF EXISTS`                  | Supprime une procédure avant recréation                                       |
| `SHOW PROCEDURE STATUS`                     | Liste les procédures et leurs métadonnées (dont `Security_type` et `Definer`) |
| `SHOW CREATE PROCEDURE`                     | Affiche la définition SQL complète de la procédure                            |
| `DECLARE`                                   | Déclare une variable locale dans `BEGIN ... END`                              |
| `IN` / `OUT` / `INOUT`                      | Modes de passage des paramètres                                               |
| `SQL SECURITY DEFINER`                      | Exécute avec les privilèges du `DEFINER` (par défaut)                         |
| `SQL SECURITY INVOKER`                      | Exécute avec les privilèges de l'appelant                                     |
| `EXISTS (...)`                              | Test d'existence rapide                                                       |
| `START TRANSACTION` / `COMMIT` / `ROLLBACK` | Gestion transactionnelle                                                      |