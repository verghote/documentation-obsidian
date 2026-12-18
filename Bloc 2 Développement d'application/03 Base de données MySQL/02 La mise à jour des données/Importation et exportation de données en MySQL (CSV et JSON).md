
# 1. Importation de données au format CSV

La commande `LOAD DATA [LOCAL] INFILE` permet d'aller chercher des données dans un fichier texte (`.txt`, `.csv`, etc.) pour les importer directement dans une table SQL existante.

## Syntaxe générale

```sql
LOAD DATA [LOCAL] INFILE '/chemin/fichier.txt'
INTO TABLE nomTable
FIELDS TERMINATED BY ';'
LINES TERMINATED BY '\n';
```

| Clause | Rôle |
| :--- | :--- |
| `LOCAL` | Recherche le fichier sur le poste client (facultatif) |
| `INTO TABLE nomTable` | Nom de la table cible qui recevra les données |
| `FIELDS TERMINATED BY ';'` | Caractère de séparation des colonnes |
| `LINES TERMINATED BY '\n'` | Caractère de fin de ligne (fin d'enregistrement) |

> **Astuce :** si le fichier CSV contient une ligne d'en-têtes (noms des colonnes), on ajoute généralement `IGNORE 1 LINES` avant la fin de l'instruction pour ne pas l'importer comme une donnée.

## Importation côté serveur (`LOAD DATA INFILE`)

Sans le mot-clé `LOCAL`, le fichier doit se trouver **côté serveur**, impérativement dans le répertoire autorisé par la variable globale `secure_file_priv`.

* **Avantages :** méthode plus rapide et plus sécurisée, car le fichier est lu directement par le serveur sans transiter par le réseau depuis le client.
* **Prérequis :** l'utilisateur MySQL doit disposer du privilège `FILE`.

**Connaître le répertoire autorisé (`secure_file_priv`) :**

```sql
SHOW VARIABLES LIKE 'secure_file_priv';
-- Ou :
SELECT @@secure_file_priv;
```

**Modifier ce répertoire dans le fichier de configuration `my.ini` (ou `my.cnf`) :**

```ini
[mysqld]
secure_file_priv = "c:\wamp64\tmp"
```
*(En laissant la valeur vide `""`, la restriction sur l'emplacement est levée après redémarrage du serveur.)*

## Importation côté client (`LOAD DATA LOCAL INFILE`)

Cette méthode s'utilise lorsque le fichier à importer se trouve sur le poste de travail de l'utilisateur ou sur une machine distante.

* **Inconvénients :** moins performante et moins sécurisée car le fichier est transféré du client vers le serveur avant d'être traité.
* **Configuration requise :** pour des raisons de sécurité, la directive `local_infile` est souvent désactivée par défaut. En cas d'erreur :
  ```text
  [42000][3948] Loading local data is disabled; this must be enabled on both the client and server sides
  ```
  Il faut l'activer **à la fois côté serveur et côté client** :

1. **Côté serveur (via SQL ou `my.ini`) :**
   ```sql
   SET GLOBAL local_infile = true;
   ```
   Ou de manière permanente dans `my.ini` :
   ```ini
   [mysqld]
   local_infile = "on"
   ```

2. **Côté client (exemple dans l'IDE DataGrip) :**
   `Database` $\rightarrow$ `Properties` $\rightarrow$ `Advanced` $\rightarrow$ activer `allowLoadLocalInfile`.

# 2. Exportation des données au format CSV

La commande `SELECT ... INTO OUTFILE` permet d'exporter le résultat d'une requête directement dans un fichier CSV sur le serveur.

## Syntaxe générale

```sql
SELECT nomColonne, ...
FROM nomTable
INTO OUTFILE '/chemin/fichier.csv'
FIELDS ENCLOSED BY '' TERMINATED BY ';' ESCAPED BY '"'
LINES TERMINATED BY '\r\n';
```

| Clause | Rôle |
| :--- | :--- |
| `INTO OUTFILE` | Chemin et nom du fichier CSV à créer (le fichier ne doit pas déjà exister) |
| `FIELDS ENCLOSED BY` | Caractère entourant chaque valeur (ex. `'"'` ou `''`) |
| `TERMINATED BY` | Caractère séparant les colonnes (ex. `';'`) |
| `ESCAPED BY` | Caractère d'échappement si une valeur contient le séparateur |
| `LINES TERMINATED BY` | Caractère(s) de fin de ligne (`'\r\n'` sous Windows, `'\n'` sous Linux/macOS) |

> **Sécurité :** tout comme pour `LOAD DATA INFILE`, le fichier ne peut être généré que dans le répertoire défini par la variable globale `secure_file_priv`.

# 3. Importation de données au format JSON

MySQL ne sait pas charger directement un tableau JSON (`JSON array`) dans une table relationnelle classique. Il faut passer par une **table intermédiaire** contenant une colonne de type `JSON` :

```sql
CREATE TABLE nomtable_json (
    data JSON NOT NULL
);
```

## Limite de `LOAD DATA INFILE` avec le JSON

L'instruction `LOAD DATA INFILE` peut être utilisée si le fichier contient **un objet JSON valide par ligne** (format *NDJSON / JSON Lines*) :

```sql
LOAD DATA INFILE '/chemin/nom_fichier.json'
INTO TABLE nomtable_json
CHARACTER SET utf8mb4
(data);
```

En revanche, `LOAD DATA INFILE` ne sait pas importer un fichier JSON « structuré » sur plusieurs lignes (tableau global `[ ... ]` ou objets indentés), car il découpe le fichier ligne par ligne.

## Solution : insertion en un seul bloc (puis extraction avec `JSON_TABLE`)

La solution consiste à insérer le contenu complet du JSON en un seul bloc via `INSERT` :

```sql
INSERT INTO nomtable_json (data)
VALUES ('[ { "id": 1, "nom": "..." }, { "id": 2, "nom": "..." } ]');
```

*(Ensuite, la fonction SQL `JSON_TABLE()` permet d'exploiter ce bloc JSON comme une table relationnelle pour alimenter vos tables définitives via `INSERT INTO ... SELECT`.)*

# 4. Exportation de données au format JSON

En combinant les fonctions `JSON_OBJECT()` (qui transforme chaque ligne en objet JSON) et `JSON_ARRAYAGG()` (qui regroupe tous les objets dans un tableau JSON unique), on peut exporter une table complète au format JSON :

```sql
SELECT JSON_ARRAYAGG(
    JSON_OBJECT(
        'nomColonne1', nomColonne1,
        'nomColonne2', nomColonne2
    )
)
INTO OUTFILE '/chemin/vers/votre/fichier.json'
FROM nomTable;
```

> **À noter :** comme pour l'export CSV, le fichier de destination doit se situer dans le dossier autorisé par `secure_file_priv` et ne doit pas exister au préalable.