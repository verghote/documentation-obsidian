# 1. Jeu de caractères (Character Set)

Un **jeu de caractères** définit un ensemble de symboles (lettres, chiffres, ponctuation, symboles spéciaux) et associe un code numérique à chacun d'eux.  
L'**encodage** (ou codage) définit quant à lui la manière dont ces codes sont représentés en mémoire (en bits et en octets).

## Les principaux jeux de caractères

## `latin1` (ISO-8859-1 / Windows-1252)
* **Principe :** Encodage mono-octet conçu pour les langues d'Europe de l'Ouest. Il représente les caractères ASCII ainsi que certaines lettres accentuées (`é`, `è`, `à`, `ç`…).
* **Avantages :** Compact et rapide (1 octet par caractère).
* **Limites :** Ne prend pas en charge les alphabets non européens (cyrillique, arabe, grec…), les écritures asiatiques (chinois, japonais, coréen), les symboles Unicode étendus ni les émojis.
* **Usage actuel :** Considéré comme obsolète pour les nouveaux projets. Il subsiste uniquement dans d'anciennes bases de données pour des raisons historiques.

## `utf8` et `utf8mb3` (Unicode sur 3 octets maximum)
* **Principe :** Dans MySQL, `utf8` est historiquement un alias de `utf8mb3`. Contrairement à ce que son nom suggère, il s'agit d'une implémentation **incomplète** d'UTF-8 limitée à **3 octets maximum par caractère**.
* **Limites :** Il ne couvre que le plan multilingue de base (*BMP — Basic Multilingual Plane*). Il est incapable de stocker les caractères Unicode supplémentaires situés hors du BMP, notamment les **émojis**, certains caractères asiatiques (CJK étendus) et divers symboles mathématiques ou musicaux.
* **Statut :** Déprécié dans les versions récentes de MySQL au profit de `utf8mb4`.

## `utf8mb4` (Unicode complet sur 4 octets maximum)
* **Principe :** Implémentation complète du standard UTF-8 utilisant jusqu'à **4 octets par caractère**.
* **Avantages :** Prend en charge l'intégralité des caractères Unicode, y compris tous les émojis récents, les écritures asiatiques complètes et les symboles rares.
* **Usage actuel :** Standard recommandé pour toutes les bases de données modernes sous MySQL et MariaDB.

| Jeu de caractères | Taille max / caractère | Couverture | Statut |
| :--- | :--- | :--- | :--- |
| `latin1` | 1 octet | Europe de l'Ouest uniquement | Obsolète |
| `utf8` / `utf8mb3` | 3 octets | Unicode de base (BMP), sans émojis | Déprécié |
| `utf8mb4` | 4 octets | **Tout Unicode** (accents, CJK, émojis) | **Recommandé** |

# 2. Collation (Interclassement)

Une **collation** (ou interclassement) est un ensemble de règles qui détermine comment les chaînes de caractères d'un jeu donné sont **comparées** (égalité `=`, recherche `LIKE`, unicité `UNIQUE`) et **triées** (`ORDER BY`).

Elle précise notamment :
* la sensibilité à la **casse** (majuscules / minuscules),
* la sensibilité aux **accents** et signes diacritiques,
* l'**ordre de tri linguistique** (gestion des ligatures comme `œ`/`oe` ou `ß`/`ss`).

## Suffixes courants des collations

Le nom d'une collation commence toujours par le jeu de caractères auquel elle est rattachée (ex. `utf8mb4_...`) et se termine par un suffixe indiquant son comportement :

* **`_bin` (Binary) :** Comparaison stricte basée uniquement sur la valeur binaire des octets. Sensible à la casse et aux accents (`'A'` $\neq$ `'a'`, `'e'` $\neq$ `'é'`).
* **`_cs` (Case Sensitive) :** Comparaison linguistique sensible à la casse (`'A'` $\neq$ `'a'`).
* **`_ci` (Case Insensitive) :** Comparaison linguistique insensible à la casse (`'A'` $=$ `'a'`), et généralement insensible aux accents (`'e'` $=$ `'é'` $=$ `'è'`) sur les collations standard.

## Comparaison des collations `utf8mb4` courantes

* **`utf8mb4_general_ci` :** Insensible à la casse et aux accents. Utilise des règles de comparaison simplifiées caractère par caractère (ne reconnaît pas certaines équivalences linguistiques comme `ß` $=$ `ss` ou `œ` $=$ `oe`).
* **`utf8mb4_unicode_ci` :** Insensible à la casse et aux accents. Applique les règles standard Unicode (UCA) avec un tri linguistique fidèle (notamment pour le français et les langues européennes). **Compatible à la fois avec MySQL et MariaDB.**
* **`utf8mb4_0900_ai_ci` :** Collation par défaut depuis MySQL 8.0 (`ai` = *accent insensitive*, `ci` = *case insensitive*). Très précise, mais **non reconnue par MariaDB**.

> **Portabilité MySQL / MariaDB :** Si une base doit pouvoir être exportée et réimportée entre MySQL et MariaDB (ou entre différentes versions), privilégiez **`utf8mb4_unicode_ci`**.


# 3. Configuration et mise en place dans la base de données

Le jeu de caractères et la collation peuvent être définis à plusieurs niveaux hiérarchiques (du plus général au plus spécifique) :

## 3.1. Au niveau du serveur (`my.ini` / `my.cnf`)

```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
```

## 3.2. À la création de la base de données

```sql
CREATE DATABASE nom_base
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

## 3.3. À la création d'une table ou d'une colonne

Une table hérite par défaut des paramètres de la base, et une colonne hérite de ceux de sa table, sauf surcharge explicite :

```sql
CREATE TABLE ma_table (
    nom_champ VARCHAR(30) NOT NULL,
    code_strict VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL
) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

* Avec `utf8mb4_bin`, `'Admin'` et `'admin'` sont considérés comme **différents**.
* Avec `utf8mb4_unicode_ci`, `'Admin'` et `'admin'` sont considérés comme **identiques**.

## 3.4. Modification d'une base, d'une table ou de ses colonnes existantes

* **Modifier les valeurs par défaut de la base** *(n'affecte pas les tables déjà créées)* :
  ```sql
  ALTER DATABASE nom_base
      CHARACTER SET = utf8mb4
      COLLATE = utf8mb4_unicode_ci;
  ```

* **Modifier les valeurs par défaut d'une table** *(n'affecte pas les colonnes déjà créées)* :
  ```sql
  ALTER TABLE nom_table
      DEFAULT CHARACTER SET utf8mb4
      COLLATE utf8mb4_unicode_ci;
  ```

* **Convertir réellement une table et toutes ses colonnes existantes :**
  ```sql
  ALTER TABLE nom_table
      CONVERT TO CHARACTER SET utf8mb4
      COLLATE utf8mb4_unicode_ci;
  ```

## 3.5. Forcer une collation dans une requête `SELECT`

Il est possible de surcharger ponctuellement la collation lors d'une recherche ou d'un tri (par exemple pour rendre une recherche sensible à la casse et aux accents) :

```sql
SELECT *
FROM voilier
WHERE skipper LIKE '%é%' COLLATE utf8mb4_bin;
```

---

# 4. Résoudre les conflits de collation (`ERROR 1267`)

Lorsque deux expressions comparées utilisent des collations incompatibles, MySQL/MariaDB renvoie l'erreur suivante :

```text
ERROR 1267 (HY000): Illegal mix of collations (collation1,IMPLICIT) and (collation2,IMPLICIT) for operation '='
```

## Cas 1 : Conflit entre deux colonnes de tables
Uniformisez durablement le jeu de caractères et la collation des colonnes concernées :

```sql
ALTER TABLE clients
    MODIFY nom VARCHAR(50)
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

## Cas 2 : Conflit avec une variable, un paramètre ou une chaîne saisie
Convertissez explicitement la valeur dans le jeu de caractères et la collation de la colonne cible :

```sql
SELECT id, nom, prenom
FROM nom_table
WHERE type = CONVERT(@valeur USING utf8mb4) COLLATE utf8mb4_unicode_ci;
```

*(Vérifiez également que la connexion client utilise bien `utf8mb4`, par exemple via `SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci;` ou dans la configuration du connecteur applicatif.)*