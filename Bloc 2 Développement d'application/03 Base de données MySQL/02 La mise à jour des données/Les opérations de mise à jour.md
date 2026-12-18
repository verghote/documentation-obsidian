
# Mise à jour des données en MySQL

# 1. L'ajout (`INSERT`)

## Insertion d'une occurrence avec `VALUES`

```sql
INSERT INTO nomtable (nomcolonne, nomcolonne, ...)
VALUES (expression, expression, ...);
```

* Une `expression` peut être une valeur littérale (encadrée par des apostrophes `'...'` pour les chaînes de caractères et les dates), une formule simple ou une sous-requête retournant une seule valeur (scalaire).
* MySQL accepte également le mot-clé `VALUE` au singulier.

**Exemple : ajout d'un client**

```sql
INSERT INTO client (id, nom, idcategorie)
VALUES (5, 'Berthe Marie', 2);
```

**Exemple : ajout d'un client avec récupération de l'identifiant de catégorie**

```sql
INSERT INTO client (id, nom, idcategorie)
VALUES (5, 'Berthe Marie', (SELECT id FROM categorie WHERE nom = 'Particulier'));
```

## Insertion d'une occurrence avec la clause `SET` (spécificité MySQL)

MySQL permet d'écrire une insertion avec la syntaxe `SET` (proche de celle de `UPDATE`), ce qui facilite la lecture et la mutualisation des affectations de colonnes (notamment dans une couche d'accès aux données en PHP) :

```sql
INSERT INTO nomtable
SET col1 = expression1,
    col2 = expression2,
    ...;
```

**Exemple : ajout d'un client avec `SET`**

```sql
INSERT INTO client
SET id = 5,
    nom = 'Berthe Marie',
    idcategorie = 2;
```

> **À noter :** la syntaxe `INSERT INTO ... SET` est propre à MySQL / MariaDB (elle ne fait pas partie du SQL standard et ne fonctionne pas sous PostgreSQL).

## Insertion de plusieurs occurrences

```sql
INSERT INTO nomtable (nomcolonne, nomcolonne, ...)
VALUES
    (expression, expression, ...),
    (expression, expression, ...),
    ...;
```

## Insertion à partir d'une autre table (`INSERT ... SELECT`)

```sql
INSERT INTO nomtable (nomcolonne, nomcolonne, ...)
SELECT nomcolonne, nomcolonne, ...
FROM nomtable [, nomtable ...]
[WHERE condition];
```

## Insertion depuis un fichier texte (`LOAD DATA`)

```sql
LOAD DATA LOCAL INFILE 'donnee.txt'
INTO TABLE nomtable
[FIELDS TERMINATED BY ';' ESCAPED BY '\\'];
```

*(Voir la section importation plus loin dans le document pour les droits et options selon la configuration.)*

## Contraintes à respecter lors d'un ajout

* Absence de doublon sur la clé primaire (ou contrainte d'unicité).
* Présence d'une valeur existante pour une clé étrangère (ou `NULL` si la colonne l'autorise).
* Respect des types de données et contraintes (`NOT NULL`, `CHECK`, etc.).

# 2. La modification (`UPDATE`)

```sql
UPDATE nomtable [, nomtable ...]
SET nomcolonne = expression [, nomcolonne = expression, ...]
[WHERE condition];
```

* **Sans clause `WHERE`, toutes les lignes de la table sont modifiées.**
* En MySQL, vous pouvez lister plusieurs tables après `UPDATE` : la première est modifiée, et les suivantes servent à filtrer ou fournir des valeurs.

**Exemple : modification du nom d'un client**

```sql
UPDATE client
SET nom = 'Berthe Marie-Odile'
WHERE id = 5;
```

**Exemple : modification de la catégorie à partir de son nom**

```sql
UPDATE client
SET idcategorie = (SELECT id FROM categorie WHERE nom = 'grossiste')
WHERE id = 5;
```

**Spécificité MySQL : jointure dans `UPDATE`**

```sql
UPDATE client, categorie
SET client.idcategorie = categorie.id
WHERE client.idcategorie = categorie.id
  AND client.id = 5;
```

## Modification à partir de données d'une autre table

Pour mettre à jour une table à partir d'une autre (par exemple mettre à jour les tarifs depuis une table `nouveautarif`) :

* **Version standard SQL (avec sous-requêtes corrélées)** — ne pas oublier le `WHERE` sur la requête principale pour ne pas écraser les autres lignes avec `NULL` :

```sql
UPDATE produit
SET prix = (
    SELECT prix
    FROM nouveautarif
    WHERE idproduit = produit.id
)
WHERE id IN (SELECT idproduit FROM nouveautarif);
```

* **Spécificité MySQL (avec jointure)** :

```sql
UPDATE produit, nouveautarif
SET produit.prix = nouveautarif.prix
WHERE produit.id = nouveautarif.idproduit;
```

**Exemple particulier : retirer les accents d'une colonne texte**

```sql
UPDATE coureur
SET prenom = CONVERT(prenom USING ascii);
```

## Contraintes lors d'une modification

* La nouvelle valeur doit respecter les contraintes définies sur la colonne (type, contrainte `CHECK`, contrainte d'unicité, contrainte de référence).
* Si une clé étrangère est configurée avec `ON UPDATE CASCADE`, la modification de la clé primaire dans la table de référence entraîne automatiquement la modification de cette valeur dans les tables liées.

# 3. La suppression (`DELETE` et `TRUNCATE`)

## Suppression avec `DELETE FROM`

```sql
DELETE FROM nomtable
[WHERE condition];
```

* Sans la clause `WHERE`, tous les enregistrements sont supprimés. En mode sécurisé (`sql_safe_updates`), MySQL bloque un `DELETE` ou `UPDATE` sans `WHERE` utilisant une clé. Pour le désactiver temporairement :

```sql
SET sql_safe_updates = 0;
```

* Un enregistrement ne peut pas être supprimé si cela viole une contrainte de clé étrangère, sauf si la relation est définie avec `ON DELETE CASCADE`.

**Exemples**

```sql
-- Suppression du client 5
DELETE FROM client WHERE id = 5;

-- Suppression de tous les clients grossistes
DELETE FROM client
WHERE idcategorie = (SELECT id FROM categorie WHERE libelle = 'grossiste');
```

## Suppression multi-tables (`DELETE ... FROM ... JOIN`)

```sql
DELETE client
FROM client
JOIN categorie ON categorie.id = client.idcategorie
WHERE categorie.libelle = 'grossiste';
```

MySQL permet de placer plusieurs tables dans la clause `DELETE` afin de réaliser la suppression dans plusieurs tables en une seule opération (utile lorsque la suppression en cascade n'est pas activée entre les tables) :

```sql
DELETE dossier, tache
FROM dossier
JOIN tache ON dossier.id = tache.iddossier
WHERE dossier.id = 10146;
```

## Suppression totale rapide (`TRUNCATE TABLE`)

```sql
TRUNCATE TABLE nomtable;
```

* L'instruction `TRUNCATE` permet de supprimer toutes les occurrences plus rapidement que `DELETE FROM`.
* Elle réinitialise également la valeur d'un champ de type `AUTO_INCREMENT`.
* Elle est impossible si la table est référencée par une contrainte d'intégrité référentielle.

# 4. Mise à jour dans une transaction

Une transaction permet d'exécuter de façon indivisible une suite d'instructions SQL :

* Démarrer une transaction : `START TRANSACTION;`
* Valider la transaction : `COMMIT;` (rend permanentes les modifications effectuées depuis le début de la transaction)
* Annuler la transaction : `ROLLBACK;` (efface toutes les modifications effectuées dans la transaction courante)

> **Attention :** si une contrainte n'est pas respectée lors de l'exécution d'une instruction SQL, cela ne met pas fin automatiquement à la transaction (pas de rollback automatique). L'instruction fautive est refusée, mais la transaction reste ouverte. La gestion transactionnelle s'effectue généralement depuis le langage hôte.

## Exemple en PHP (PDO)

```php
$db = Database::getInstance();
$db->beginTransaction();

try {
    // Ajout d'une vente
    $sql = "INSERT INTO vente (date_vente, total) VALUES (:date_vente, :total)";
    $cmd = $db->prepare($sql);
    $cmd->execute([
        'date_vente' => $dateVente,
        'total' => $total,
    ]);

    // Récupération de l'id attribué à la vente
    $idVente = (int)$db->lastInsertId();

    // Ajout des produits vendus dans la table detailVente
    $sqlDetail = "INSERT INTO detailVente (idVente, idProduit, qte) VALUES (:idVente, :idProduit, :qte)";
    $cmdDetail = $db->prepare($sqlDetail);

    foreach ($lesProduits as $ligne) {
        $cmdDetail->execute([
            'idVente' => $idVente,
            'idProduit' => $ligne['idProduit'],
            'qte' => $ligne['qte'],
        ]);
    }

    $db->commit();
} catch (Throwable $e) {
    $db->rollBack();
    throw $e;
}
```

# 5. Cas particulier d'un champ `AUTO_INCREMENT`

* Ce champ s'incrémente automatiquement à chaque ajout.
* MySQL permet cependant de renseigner explicitement la valeur de ce champ lors d'un `INSERT` (par exemple pour réutiliser des numéros supprimés), tant qu'il n'y a pas de conflit avec une valeur existante.
* Modifier la prochaine valeur de l'auto-incrément :

```sql
ALTER TABLE membre AUTO_INCREMENT = 1;
```

Si cette valeur n'est pas utilisée, le prochain enregistrement portera ce numéro ; sinon il recevra la valeur la plus grande déjà utilisée + 1.

# 6. Respect des contraintes d'intégrité lors des opérations de mise à jour

Lorsqu'on initialise les données de plusieurs tables, les enregistrements d'une table enfant $X$ liée par une contrainte d'intégrité à une table parente $Y$ doivent être créés après ceux de la table $Y$.

Lorsque de nombreuses tables doivent être initialisées (ou en présence de dépendances croisées), MySQL permet de désactiver temporairement les contraintes le temps d'exécuter le script, puis de les réactiver :

```sql
-- Désactiver les contraintes
SET FOREIGN_KEY_CHECKS = 0;

-- Exécution des insertions / restaurations...

-- Réactiver les contraintes
SET FOREIGN_KEY_CHECKS = 1;
```

# 7. Ajouter ou remplacer si la clé existe (`ON DUPLICATE KEY UPDATE`)

Il est possible de modifier le comportement de l'instruction `INSERT` afin d'éviter une erreur en cas de doublon sur la clé primaire ou une clé unique, et de mettre à jour les autres colonnes à la place :

```sql
INSERT INTO nomtable (id, nomcolonnea, nomcolonneb)
VALUES
    (1, 'Valeur A1', 'Valeur B1'),
    (2, 'Valeur A2', 'Valeur B2')
ON DUPLICATE KEY UPDATE
    nomcolonnea = VALUES(nomcolonnea),
    nomcolonneb = VALUES(nomcolonneb);
```

*(À noter : à partir de MySQL 8.0.20, l'utilisation d'un alias de ligne est recommandée à la place de `VALUES(colonne)` dans la clause `ON DUPLICATE KEY UPDATE`.)*

```mysql
INSERT INTO nomtable (id, nomcolonnea, nomcolonneb)
VALUES
    (1, 'Valeur A1', 'Valeur B1'),
    (2, 'Valeur A2', 'Valeur B2')
AS nouvelle_ligne
ON DUPLICATE KEY UPDATE
    nomcolonnea = nouvelle_ligne.nomcolonnea,
    nomcolonneb = nouvelle_ligne.nomcolonneb;
```
