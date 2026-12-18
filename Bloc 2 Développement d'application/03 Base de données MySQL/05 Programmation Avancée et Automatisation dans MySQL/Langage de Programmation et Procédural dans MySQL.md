
Le langage SQL de base permet d'effectuer des requêtes déclaratives (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). Pour introduire une logique algorithmique complexe, MySQL propose des extensions procédurales utilisables au sein des **procédures stockées**, **fonctions**, **déclencheurs (triggers)** et **événements**.
# 1. Les Variables

MySQL distingue trois catégories de variables selon leur portée et leur usage.

## 1.1 Types de variables

| Type | Portée / Durée de vie | Préfixe | Nécessite une déclaration ? | 
| ----- | ----- | ----- | ----- | 
| **Variable locale** | Limitée au bloc `BEGIN ... END` | Aucun | **Oui** (via `DECLARE`) | 
| **Variable utilisateur** | Propre à la session courante du client | `@` | **Non** | 
| **Variable système (globale/session)** | Configuration du serveur | `@@` | **Non** | 

> **Note :** Pour consulter la liste des variables système : `SHOW VARIABLES;`

## 1.2 Syntaxe et Exemples

## A. Variables locales

Les variables locales doivent **obligatoirement** être déclarées au début du bloc `BEGIN ... END` avant toute autre instruction SQL.

```sql
-- Déclaration
DECLARE nomClient CHAR(30) DEFAULT 'Non renseigné';
DECLARE totalVentes DECIMAL(10, 2) DEFAULT 0.00;

-- Affectation directe
SET nomClient = 'Legrand';

-- Affectation depuis un SELECT (la requête doit retourner UNE SEULE ligne)
SELECT nom INTO nomClient 
FROM client 
WHERE id = 2;
```

## B. Variables utilisateur

Ces variables sont conservées pendant toute la durée de la connexion du client et ne nécessitent pas de déclaration préalable.

```sql
-- Affectation directe
SET @nom = 'Legrand';
SET @dateMax = CURDATE() - INTERVAL 17 YEAR;

-- Affectation de plusieurs valeurs depuis un SELECT
SELECT nom, prenom 
INTO @nom, @prenom 
FROM client 
WHERE id = 2;
```


# 2. Structures de Contrôle (Conditions et Boucles)

## 2.1 Structures Conditionnelles (Alternatives)

## Structure `IF ... THEN ... ELSE`

Utilisée uniquement dans le code procédural (`BEGIN ... END`).

```sql
IF condition THEN
    -- instructions
ELSEIF autre_condition THEN
    -- instructions
ELSE
    -- instructions
END IF;
```

## Structure `CASE` (Instruction procédurale)

Permet de choisir un bloc d'instructions en fonction d'une valeur ou d'expressions.

```sql
-- Forme 1 : Sélection sur la valeur d'une variable
CASE variable
    WHEN valeur1 THEN instruction1;
    WHEN valeur2 THEN instruction2;
    ELSE instruction_par_defaut;
END CASE;

-- Forme 2 : Conditions explicites
CASE
    WHEN condition1 THEN instruction1;
    WHEN condition2 THEN instruction2;
    ELSE instruction_par_defaut;
END CASE;
```

> **Attention (Code d'erreur 1339) :** Dans un bloc procédural, si aucune clause `WHEN` n'est vérifiée et qu'aucun `ELSE` n'est défini, MySQL lève l'erreur :
> `Error Code: 1339. Case not found for CASE statement`.

## 2.2 Structures Répétitives (Boucles)

Il est recommandé de nommer les boucles avec une **étiquette** (`etiquette:`) afin de faciliter la lecture et de pouvoir utiliser `LEAVE` ou `ITERATE`.

## Boucle `WHILE`

Évalue la condition **avant** chaque exécution.

```sql
etiquette_while: WHILE condition DO
    -- instructions
END WHILE etiquette_while;
```

## Boucle `REPEAT`

Évalue la condition **après** chaque exécution (exécutée au moins une fois).

```sql
etiquette_repeat: REPEAT
    -- instructions
UNTIL condition -- Pas de point-virgule ici
END REPEAT etiquette_repeat;
```

## Boucle `LOOP`

Boucle infinie par défaut ; la sortie s'effectue obligatoirement avec une instruction `LEAVE`.

```sql
etiquette_loop: LOOP
    -- instructions
    IF condition_de_sortie THEN
        LEAVE etiquette_loop;
    END IF;
END LOOP etiquette_loop;
```

## 2.3 Contrôle de Boucle (`LEAVE` et `ITERATE`)

* **`LEAVE etiquette`** : Équivalent du `break` (interrompt et sort immédiatement de la boucle référencée par l'étiquette).
* **`ITERATE etiquette`** : Équivalent du `continue` (saute le reste du bloc d'instructions et passe à l'itération suivante).


# 3. Utilisation des Expressions Conditionnelles dans les requêtes `SELECT`

En dehors du code procédural, on peut utiliser des fonctions et expressions conditionnelles directement dans des requêtes SQL standard.

## 3.1 Fonction `IF()`

Syntaxe : `IF(condition, valeur_si_vrai, valeur_si_faux)`

```sql
SELECT 
    nom,
    salaire,
    IF(salaire > 50000, 'Élevé', 'Standard') AS categorie_salaire,
    IF(departement = 'ventes', 'Commercial', 
        IF(departement = 'it', 'Technique', 'Autre')) AS type_poste
FROM employe;
```

## 3.2 Expression `CASE` (au sein d'un `SELECT`)

Différente du `CASE` procédural, elle ne nécessite pas de `END CASE` mais un simple `END`. Si aucune condition n'est vraie et sans clause `ELSE`, elle retourne `NULL` sans lever d'erreur.

```sql
SELECT 
    nom,
    salaire,
    CASE 
        WHEN salaire > 50000 THEN 'Élevé'
        ELSE 'Standard'
    END AS categorie_salaire,
    CASE departement
        WHEN 'ventes' THEN 'Commercial'
        WHEN 'it' THEN 'Technique'
        ELSE 'Autre'
    END AS type_poste
FROM employe;
```


# 4. Les Curseurs (Cursors)

## 4.1 Définition et Caractéristiques

Un **curseur** est une structure permettant de parcourir séquentiellement (ligne par ligne) le résultat d'une requête `SELECT` à l'intérieur d'une procédure stockée ou d'une fonction.

Les curseurs MySQL ont trois caractéristiques majeures :
* **Read-only** (lecture seule) : On ne peut pas modifier la table sous-jacente directement via le curseur.
* **Non-scrollable** : Le parcours se fait uniquement vers l'avant (impossible de revenir en arrière ou de sauter à un index spécifique).
* **Asensitive** : MySQL peut ou non créer une copie temporaire de la table de résultat (les modifications ultérieures sur les données réelles pendant la boucle peuvent ne pas être reflétées).

> **Documentation officielle :** [MySQL Reference Manual - Cursors](https://dev.mysql.com/doc/refman/9.2/en/cursors.html)

## 4.2 Ordre Obligatoire des Déclarations dans un bloc `BEGIN ... END`

Dans MySQL, les éléments doivent être déclarés **strictement** dans l'ordre suivant :
1. Les **Variables locales** (`DECLARE var ...`)
2. Les **Curseurs** (`DECLARE cursor FOR ...`)
3. Les **Gestionnaires d'erreurs / Handlers** (`DECLARE HANDLER FOR ...`)

## 4.3 Les 4 Étapes de Manipulation d'un Curseur

| Étape | Instruction | Description |
| ----- | ----------- | ----------- |
| **1. Déclaration** | `DECLARE nomCurseur CURSOR FOR SELECT ...;` | Associe un nom de curseur à une requête SQL. |
| **2. Ouverture** | `OPEN nomCurseur;` | Exécute la requête et initialise le pointeur de lecture. |
| **3. Lecture** | `FETCH nomCurseur INTO var1, var2, ...;` | Lit la ligne courante et fait avancer le pointeur. |
| **4. Fermeture** | `CLOSE nomCurseur;` | Libère la mémoire associée au résultat du curseur. |

## 4.4 Détection de la fin du curseur (`NOT FOUND Handler`)

Pour savoir quand la boucle de lecture doit s'arrêter, on capture la condition de fin de données au moyen d'un **Handler** :

```sql
DECLARE finCurseur BOOLEAN DEFAULT FALSE;
DECLARE CONTINUE HANDLER FOR NOT FOUND SET finCurseur = TRUE;
```

* **`NOT FOUND`** est un alias standard pour le code `SQLSTATE '02000'` (aucune donnée renvoyée par le `FETCH`).
* **`CONTINUE`** indique à MySQL de ne pas interrompre l'exécution de la procédure mais d'exécuter simplement l'instruction `SET finCurseur = TRUE`.


# 5. Exemples Concrets d'Application

## 5.1 Exemples de Boucles Simples avec Procédures

```sql
-- 1. Exemple WHILE
DELIMITER //
CREATE PROCEDURE exWhile()
BEGIN
    DECLARE i INT DEFAULT 1;

    WHILE i <= 10 DO
        SELECT i;
        SET i = i + 1;
    END WHILE;
END //
DELIMITER ;

-- 2. Exemple REPEAT
DELIMITER //
CREATE PROCEDURE exRepeat()
BEGIN
    DECLARE i INT DEFAULT 1;

    REPEAT
        SELECT i;
        SET i = i + 1;
    UNTIL i > 10
    END REPEAT;
END //
DELIMITER ;

-- 3. Exemple LOOP avec LEAVE
DELIMITER //
CREATE PROCEDURE exLoop()
BEGIN
    DECLARE i INT DEFAULT 0;

    Et1: LOOP
        SET i = i + 1;
        SELECT i;
        IF i >= 10 THEN
            LEAVE Et1;
        END IF;
    END LOOP Et1;
END //
DELIMITER ;
```

## 5.2 Exemple Pratique de Curseur : Archiver des Ventes

## Contexte et Modèle de Données

Soit les deux tables suivantes :
* **`vente`** (`id`, `date`, `idClient`, `montant`) : Contient les ventes non encore archivées.
* **`caClient`** (`idClient`, `annee`, `ca`) : Clé primaire composée (`idClient`, `annee`). Stocke le chiffre d'affaires cumulé par client et par année.

**Objectif :** Parcourir les ventes regroupées par client et par année, mettre à jour le CA cumulé dans `caClient` (en créant la ligne si elle n'existe pas encore), puis vider la table `vente`.


## Option A : Version Algorithmique Classique (`WHILE NOT finCurseur`)

Cette approche effectue un premier `FETCH` avant la boucle pour initialiser les variables, puis relit la ligne suivante à la fin du bloc `WHILE`.

```sql
DELIMITER //
CREATE PROCEDURE archivageVenteWhile()
BEGIN
    -- 1. Déclarations des variables locales
    DECLARE unId, uneAnnee INT;
    DECLARE unTotal DECIMAL(7, 2);
    DECLARE finCurseur BOOLEAN DEFAULT FALSE;
    
    -- 2. Déclaration du curseur
    DECLARE listeVente CURSOR FOR
        SELECT idClient, YEAR(date), SUM(montant)
        FROM vente
        GROUP BY idClient, YEAR(date);

    -- 3. Déclaration du handler de fin
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET finCurseur = TRUE;

    -- Ouverture et 1ère lecture
    OPEN listeVente;
    FETCH listeVente INTO unId, uneAnnee, unTotal;

    -- Boucle de traitement
    WHILE NOT finCurseur DO
        IF EXISTS (SELECT 1 FROM caClient WHERE idClient = unId AND annee = uneAnnee) THEN
            UPDATE caClient 
            SET ca = ca + unTotal 
            WHERE idClient = unId AND annee = uneAnnee;
        ELSE
            INSERT INTO caClient(idClient, annee, ca) 
            VALUES (unId, uneAnnee, unTotal);
        END IF;

        -- Lecture de la ligne suivante
        FETCH listeVente INTO unId, uneAnnee, unTotal;
    END WHILE;

    CLOSE listeVente;
    
    -- Purge des ventes archivées
    DELETE FROM vente;
END //
DELIMITER ;
```


## Option B : Version avec Boucle `LOOP` et Étiquette (`LEAVE`)

Cette structure effectue le `FETCH` au début de la boucle et teste immédiatement le drapeau `finCurseur` pour en sortir.

```sql
DELIMITER //
CREATE PROCEDURE archivageVenteLoop()
BEGIN
    DECLARE unId, uneAnnee INT;
    DECLARE unTotal DECIMAL(7, 2);
    DECLARE finCurseur BOOLEAN DEFAULT FALSE;

    DECLARE listeVente CURSOR FOR
        SELECT idClient, YEAR(date), SUM(montant)
        FROM vente
        GROUP BY idClient, YEAR(date);

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET finCurseur = TRUE;

    OPEN listeVente;

    boucle_archivage: LOOP
        FETCH listeVente INTO unId, uneAnnee, unTotal;

        -- Test immédiat après la lecture
        IF finCurseur THEN
            LEAVE boucle_archivage;
        END IF;

        IF EXISTS (SELECT 1 FROM caClient WHERE idClient = unId AND annee = uneAnnee) THEN
            UPDATE caClient 
            SET ca = ca + unTotal 
            WHERE idClient = unId AND annee = uneAnnee;
        ELSE
            INSERT INTO caClient(idClient, annee, ca) 
            VALUES (unId, uneAnnee, unTotal);
        END IF;
    END LOOP boucle_archivage;

    CLOSE listeVente;
    DELETE FROM vente;
END //
DELIMITER ;
```


## Option C : Optimisation SQL (`ON DUPLICATE KEY UPDATE`)

Au lieu d'utiliser un bloc `IF EXISTS ... THEN UPDATE ... ELSE INSERT`, on peut simplifier le corps du curseur en utilisant la clause native MySQL `ON DUPLICATE KEY UPDATE` (valide car `(idClient, annee)` forme la clé primaire de `caClient`) :

```sql
-- Alternative plus concise du traitement à l'intérieur de la boucle :
INSERT INTO caClient (idClient, annee, ca)
VALUES (unId, uneAnnee, unTotal)
ON DUPLICATE KEY UPDATE ca = ca + VALUES(ca);
```