# Introduction

Une **fonction stockée** (*Stored Function*) est un programme enregistré dans le serveur MySQL qui **retourne obligatoirement une valeur**.

Elle est comparable à une fonction d'un langage de programmation comme C#, Java ou PHP.

Contrairement à une procédure stockée, une fonction peut être utilisée directement dans une requête SQL.

Exemples :

```sql
SELECT getNom(1);
```

```sql
SELECT prixHT, calculTVA(prixHT)
FROM produit;
```

# Procédure ou fonction ?

Les procédures et les fonctions sont très proches mais n'ont pas le même objectif.

| Procédure | Fonction |
|-----------|----------|
| Peut retourner plusieurs résultats | Retourne une seule valeur |
| Utilise CALL | Utilisée dans un SELECT |
| Peut modifier les données | Ne doit pas modifier l'état de la base |
| Paramètres IN, OUT et INOUT | Paramètres IN uniquement |
| Pas de RETURN obligatoire | RETURN obligatoire |

En règle générale :

- **une procédure réalise une action** ;
- **une fonction calcule une valeur**.

# Création d'une fonction

La création d'une fonction s'effectue avec l'instruction `CREATE FUNCTION`.
## Syntaxe

```sql
CREATE FUNCTION nomFonction(paramètre type, ...)
RETURNS type
[DETERMINISTIC]
BEGIN
    instructions
    RETURN valeur;
END;
```

+ La clause `RETURNS` indique le type de la valeur retournée.
+ Toute fonction doit obligatoirement retourner une valeur.
+ Sans instruction `RETURN`, la fonction est invalide.
+ Contrairement aux procédures, une fonction ne possède que des paramètres d'entrée.
+ Les mots-clés IN OUT INOUT ne sont pas autorisés.
+ Une fonction peut être déclarée **DETERMINISTIC**. Cela signifie que : Pour les mêmes paramètres, la fonction retournera toujours le même résultat. Cela permet à MySQL d'optimiser certaines exécutions. Le serveur peut réutiliser un résultat déjà calculé au lieu de relancer la fonction.
+ 

Exemple : Fonction retournant le nom d'un client

```sql
DELIMITER $$

CREATE FUNCTION getNom(idClient INT)

RETURNS VARCHAR(30)

BEGIN
    DECLARE nomClient VARCHAR(30)
    DEFAULT 'Inexistant';

    IF EXISTS(SELECT 1 FROM client WHERE id = idClient) THEN
        SELECT nom
        INTO nomClient
        FROM client
        WHERE id = idClient;
    END IF;

    RETURN nomClient;
END $$

DELIMITER ;
```

Utilisation

```sql
SELECT getNom(1);
```

# Utiliser une fonction dans une requête

L'un des principaux intérêts des fonctions est leur intégration dans les requêtes SQL.

```sql
SELECT id, getNom(id) 
FROM client;
```

Chaque ligne appelle automatiquement la fonction.

# Suppression d'une fonction

```sql
DROP FUNCTION IF EXISTS getNom;
```

# Afficher les fonctions

Afficher toutes les fonctions d'une base :

```sql
SHOW FUNCTION STATUS

WHERE Db = 'nomBase';
```

# Voir le code d'une fonction

```sql
SHOW CREATE FUNCTION getNom;
```

# Quelques Exemples  

calcul de l'âge

```sql
DELIMITER $$

CREATE FUNCTION age(naissance DATE)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, naissance, CURDATE());

END $$

DELIMITER ;
```

Utilisation :  SELECT   nom,    age(dateNaissance) FROM client;

catégorie de salaire

```sql
CREATE FUNCTION categorieSalaire(salaire DECIMAL(8,2))
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    IF salaire > 50000 THEN
        RETURN 'Élevé';
    END IF;
    RETURN 'Standard';
END;
```


# Tableau récapitulatif

| Élément              | Description                 |
| -------------------- | --------------------------- |
| CREATE FUNCTION      | Créer une fonction          |
| RETURNS              | Type de retour              |
| RETURN               | Valeur retournée            |
| DETERMINISTIC        | Résultat toujours identique |
| DROP FUNCTION        | Supprimer une fonction      |
| SHOW FUNCTION STATUS | Lister les fonctions        |
| SHOW CREATE FUNCTION | Afficher le code            |
| SELECT fonction()    | Exécuter une fonction       |

Une fonction doit :

- effectuer un calcul ;
- être courte ;
- retourner une seule valeur ;
- être déterministe lorsque c'est possible ;
- ne pas modifier les données.
# Procédure ou fonction ?

Utiliser une **procédure** lorsque :

- on modifie des données ;
- on retourne plusieurs informations ;
- on réalise un traitement métier.

Utiliser une **fonction** lorsque :

- on calcule une valeur ;
- on souhaite utiliser le résultat dans un SELECT ;
- on retourne une seule information.

