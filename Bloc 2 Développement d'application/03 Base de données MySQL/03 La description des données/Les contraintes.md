# Introduction

Les contraintes permettent de garantir la **cohérence**, **l'intégrité** et la **qualité** des données enregistrées dans une base de données.

Elles sont définies au niveau :

- d'une colonne ;
- d'une table ;
- de plusieurs tables.

Les contraintes sont automatiquement vérifiées par le SGBD lors des opérations :

- `INSERT`
- `UPDATE`
- `DELETE`

Si une contrainte est violée, MySQL refuse l'opération.

# 1. Définition

Une contrainte est une règle que les données doivent obligatoirement respecter.

Elle permet notamment de garantir :

- la cohérence des valeurs ;
- l'unicité des identifiants ;
- les relations entre les tables ;
- le respect des règles métier.

Exemples :

- un âge ne peut pas être négatif ;
- un client possède un identifiant unique ;
- une commande doit appartenir à un client existant ;
- une note est comprise entre 0 et 20.

# 2. Les différents types de contraintes

On distingue principalement :

| Type | Portée |
|------|---------|
| Domaine (type) | Colonne |
| NOT NULL | Colonne |
| DEFAULT | Colonne |
| CHECK | Colonne ou table |
| PRIMARY KEY | Table |
| UNIQUE | Table |
| FOREIGN KEY | Plusieurs tables |
| Contraintes métier | Plusieurs tables |

# 3. Les contraintes de domaine

Chaque colonne possède un type.

Le type limite automatiquement les valeurs possibles.

Exemple :

```sql
nom VARCHAR(30)
```

Le champ ne peut contenir qu'une chaîne de caractères de 30 caractères maximum.

Autres exemples :

```sql
age INT
```

```sql
prix DECIMAL(8,2)
```

```sql
dateCommande DATE
```

Cette contrainte est obligatoire.

# 4. La contrainte NOT NULL

Par défaut, une colonne accepte la valeur `NULL`.

La contrainte `NOT NULL` interdit cette valeur.

Exemple :

```sql
nom VARCHAR(30) NOT NULL
```

Insertion interdite :

```sql
INSERT INTO client(nom)

VALUES(NULL);
```

# 5. La valeur par défaut (DEFAULT)

Une colonne peut recevoir automatiquement une valeur.

Syntaxe :

```sql
quantite INT NOT NULL DEFAULT 1
```

Insertion :

```sql
INSERT INTO produit(nom)

VALUES('Stylo');
```

Résultat :

```
quantite = 1
```

# 6. La contrainte CHECK

Elle limite les valeurs autorisées.

Syntaxe :

```sql
CHECK(condition)
```

 Exemple : note comprise entre 0 et 20

```sql
note DECIMAL(4,2)

CHECK(note BETWEEN 0 AND 20)
```

Exemple : la civilité ne peut prendre que trois valeurs

```sql
civilite CHAR(12)  DEFAULT 'Monsieur' CHECK( civilite IN('Monsieur','Madame','Mademoiselle'))
```

Une contrainte peut comparer plusieurs colonnes.

Exemple : Le prix de vente doit être supérieur ou égal au prix d'achat.

```sql
CREATE TABLE produit(
    id INT,
    prixAchat DECIMAL(8,2),
    prixVente DECIMAL(8,2),
    CONSTRAINT ck_prix CHECK(prixVente >= prixAchat)
);
```

Cette contrainte est obligatoirement définie au niveau de la table car elle porte sur plusieurs colonnes

Une contrainte peut traduire **l'exclusivité mutuelle** (ou XOR logique) entre deux colonnes optionnelles (souvent des clés étrangères vers des tables différentes).

Exemple : une vente est rattachée **soit** à un client, **soit** à un service, mais jamais aux deux en même temps, et jamais à aucun des deux.

```sql
CREATE TABLE vente (
   id INT NOT NULL, 
   montant DECIMAL(10, 2) NOT NULL, 
   idClient INT NULL, 
   idService INT NULL, 
   CONSTRAINT pk_vente PRIMARY KEY (id), 
   CONSTRAINT fk_vente_client FOREIGN KEY (idClient) REFERENCES client(id), 
   CONSTRAINT fk_vente_service FOREIGN KEY (idService) REFERENCES service(id), 
   -- Soit (idClient rempli et idService vide), soit (idClient vide et idService rempli) 
   CONSTRAINT chk_origine_vente CHECK ( (idClient IS NOT NULL AND idService IS NULL) OR (idClient IS NULL AND idService IS NOT NULL) )
) ENGINE = InnoDB;
```
# 7. La contrainte de clé primaire

La clé primaire identifie chaque ligne de façon unique.

Caractéristiques :

- unique ;
- obligatoire ;
- ne peut être NULL ;
- une seule clé primaire par table.

 Exemple :

```sql
CREATE TABLE client(
    id INT,
    nom VARCHAR(30),
    CONSTRAINT pk_client PRIMARY KEY(id)
);
```

Une clé primaire peut comporter plusieurs colonnes.

Exemple :

```sql
CREATE TABLE detailVente(
    idVente INT,
    idProduit INT,
    quantite INT,
    CONSTRAINT pk_detail PRIMARY KEY(idVente,idProduit)
);
```

Chaque produit ne peut apparaître qu'une seule fois dans une vente.
# 8. La contrainte UNIQUE

Elle garantit l'unicité d'une colonne.

Contrairement à la clé primaire :

- plusieurs contraintes UNIQUE sont possibles ;
- elles représentent des clés candidates.

Exemple :

```sql
CREATE TABLE produit(
    id INT,
    nom VARCHAR(50),
    PRIMARY KEY(id),
    CONSTRAINT u_nom UNIQUE(nom)
);
```

Deux produits ne pourront pas porter le même nom.
La contrainte unique peut être définie au niveau de la colonne si elle porte sur une seule colonne :  nom VARCHAR(50) unique,
Les différences entre clé primaire et clé unique

| PRIMARY KEY | UNIQUE |
|--------------|---------|
|Une seule|Plusieurs possibles|
|Jamais NULL|Peut accepter NULL selon le SGBD|
|Identifie la ligne|Simple unicité|

# 12. La contrainte de clés étrangères (contrainte d'intégrité référentielle)

Une clé étrangère relie deux tables.

Elle garantit qu'une valeur existe dans la table référencée.

Exemple

```sql
CREATE TABLE commande(
    id INT,
    idClient INT,
    CONSTRAINT fk_commande_client FOREIGN KEY(idClient) REFERENCES client(id)
);
```

Par défaut, si vous ne précisez rien lors de la création de la clé étrangère, le SGBD applique la politique la plus stricte pour protéger l'intégrité des données. Cela interdit automatiquement **4 types d'actions** sur la table référençante (la table parente, ex: `client`) dès lors qu'un enregistrement possède des enfants (ex: des `commande`) :

1. **Interdiction de supprimer un parent actif :** On ne peut pas supprimer un client s'il a au moins une commande enregistrée dans la table `commande`.
    
2. **Interdiction de modifier la clé primaire d'un parent actif :** On ne peut pas modifier l'`id` d'un client si des commandes pointent vers cet ancien identifiant.

3. **Interdiction de modifier un enregistrement parent qui rendrait des enfants orphelins via un `UPDATE` (propagation amont) :** Si une table possède une relation où l'enfant peut référencer une autre partie de la clé du parent, toute modification de la clé cible qui briserait le lien est interdite.
4.  **Interdiction de supprimer ou vider la référence d'un parent si l'enfant l'exige (`RESTRICT` global) :** Le SGBD bloque toute tentative de suppression de la ligne parente tant qu'un enregistrement enfant pointe vers elle, protégeant ainsi l'intégrité référentielle de bout en bout sans action explicite de l'utilisateur.

 Il est possible d'assouplir les règles : les clauses `ON DELETE` et `ON UPDATE`

Pour éviter ces blocages stricts et automatiser le comportement de la base de données, on utilise les clauses **`ON DELETE`** (pour la suppression d'un parent) et **`ON UPDATE`** (pour la modification de la clé du parent).

Elles acceptent plusieurs options de propagation :

 1. `RESTRICT` ou `NO ACTION` (Le comportement par défaut)

C'est le mode par défaut. Si on essaie de supprimer ou de modifier un parent référencé, l'opération est **refusée** et bloquée par le SGBD.

 2. `CASCADE` (La propagation en cascade)

Si on supprime ou modifie le parent, **tous les enfants associés subissent la même action automatiquement**.

- **`ON DELETE CASCADE` :** Si on supprime un client, toutes ses commandes sont automatiquement supprimées de la table `commande`.
    
- **`ON UPDATE CASCADE` :** Si l'identifiant (`id`) d'un client change, cet identifiant est automatiquement mis à jour dans toutes ses commandes.
    

 3. `SET NULL` (Le détachement)

Si on supprime ou modifie le parent, la clé étrangère des enfants est **remise à `NULL`**.

- _Attention :_ Pour que cette option fonctionne, il faut impérativement que la colonne de la clé étrangère ait été définie avec `NULL` (et non `NOT NULL`).
    
- **Exemple :** Si on supprime un client, ses commandes ne sont pas supprimées, mais leur `idClient` passe à `NULL` (la commande devient "orpheline" d'un point de vue client, par exemple pour un historique anonymisé).
    

### Exemple complet de syntaxe avec options


```sql
CREATE TABLE commande(
    id INT,
    idClient INT NULL, -- Doit accepter NULL pour utiliser SET NULL
    
    CONSTRAINT pk_commande PRIMARY KEY (id),
    
    CONSTRAINT fk_commande_client 
        FOREIGN KEY (idClient) 
        REFERENCES client(id)
        ON DELETE SET NULL   -- Si le client est supprimé, on met l'ID à NULL dans les commandes
        ON UPDATE CASCADE    -- Si l'ID du client change, la commande suit le mouvement
);
```


13. Les contraintes métier

Certaines règles ne peuvent pas être exprimées avec les contraintes classiques.

Elles nécessitent :

- des déclencheurs (Triggers) ;
- des procédures stockées ;
- des transactions.

Exemple : une contrainte d'inclusion dont la source se trouve dans plusieurs tables 

Exemple : une contrainte de simultanéité comme : Une vente contient obligatoirement au moins un produit.

La suppression du dernier produit doit être interdite.
Cette règle nécessite :
- une transaction ;
- un Trigger.

# 14. Les assertions

Une assertion contrôle un ensemble de lignes (souvent à cheval sur plusieurs tables). Exemple : Un prospect ne peut pas être également client.

SQL

```
CREATE ASSERTION a_unique
   CHECK( NOT EXISTS(SELECT * FROM prospect p JOIN client c ON p.id=c.id)
);
```

**Rôle et intérêt principal :** L'assertion est une **contrainte globale d'intégrité** (ou contrainte inter-tables). Contrairement à une contrainte de type `CHECK` classique qui ne vérifie qu'une seule ligne de manière isolée, l'assertion permet de garantir qu'une règle métier complexe et globale reste **toujours vraie** sur l'ensemble de la base de données, quel que soit le moment ou la table modifiée.

**Le problème en pratique :** Les assertions font partie du standard SQL officiel, mais **elles ne sont implémentées par aucun des SGBD majeurs du marché** (ni par MySQL, ni par PostgreSQL, ni par Oracle), en raison du coût de performance exorbitant qu'engendrerait leur vérification à chaque modification de la base.

**L'alternative :** Pour compenser cette absence dans MySQL, on est obligé de simuler ce comportement en combinant des **triggers** (sur les tables `prospect` et `client`) pour intercepter les insertions/modifications et lever une erreur si la règle est violée.


# 15. Le problème des références circulaires pour la création des contraintes d'intégrités

Il n'est pas toujours possible de déclarer toutes les contraintes de clés étrangères directement à l'intérieur des instructions `CREATE TABLE`.

C'est le cas lorsqu'on se trouve face à une **dépendance mutuelle (ou circulaire)** : la table A a besoin que la table B existe pour créer sa clé étrangère, mais la table B a elle aussi besoin que la table A existe pour faire de même. Le SGBD se retrouve bloqué dans un problème "de la poule et de l'œuf".

#### Exemple concret : Employés et Équipes

Imaginons un système d'entreprise où :

- Un **Employé** (`employe`) est rattaché à une **Équipe** (`equipe`).
    
- Une **Équipe** est dirigée par un **Employé** désigné comme chef (`idChefEquipe`).
    

Ici, `employe` référence `equipe`, et `equipe` référence `employe`. Si l'on essaie de créer l'une avant l'autre avec sa clé étrangère, MySQL renvoie une erreur car la table cible n'existe pas encore.

#### La solution : Création en deux temps

La méthode consiste à créer les tables d'abord **sans** leurs clés étrangères circulaires, puis à les ajouter _a posteriori_ grâce à la commande `ALTER TABLE ... ADD CONSTRAINT`.


```Sql
-- Étape 1 : Création des tables avec leurs colonnes et clés primaires (sans les FK)
CREATE TABLE equipe (
    id INT PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    idChefEquipe INT NULL -- Référence vers la table employe
);

CREATE TABLE employe (
    id INT PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    idEquipe INT NULL -- Référence vers la table equipe
);

-- Étape 2 : Ajout des clés étrangères une fois que les deux tables existent
ALTER TABLE equipe
    ADD CONSTRAINT fk_equipe_chef 
    FOREIGN KEY (idChefEquipe) REFERENCES employe(id);

ALTER TABLE employe
    ADD CONSTRAINT fk_employe_equipe 
    FOREIGN KEY (idEquipe) REFERENCES equipe(id);
```

# Tableau récapitulatif

| Contrainte | Rôle |
|-------------|------|
|Type|Limiter les valeurs possibles|
|NOT NULL|Valeur obligatoire|
|DEFAULT|Valeur automatique|
|CHECK|Contrôle des valeurs|
|PRIMARY KEY|Identifiant unique|
|UNIQUE|Clé candidate|
|FOREIGN KEY|Intégrité référentielle|
|CASCADE|Propagation automatique|
|SET NULL|Remplacement par NULL|
|SET DEFAULT|Remplacement par la valeur par défaut|
# Bonnes pratiques

✔ Toujours définir une clé primaire.

✔ Nommer toutes les contraintes (`pk_client`, `fk_commande_client`, `ck_prix`...).

✔ Utiliser `CHECK` pour les contrôles simples.

✔ Utiliser les clés étrangères pour garantir l'intégrité référentielle.

✔ Éviter les suppressions en cascade lorsqu'elles peuvent entraîner des pertes importantes de données.

✔ Réserver les déclencheurs aux règles métier qui ne peuvent pas être exprimées avec des contraintes SQL.

✔ Vérifier les conséquences des actions `CASCADE`, `SET NULL` et `SET DEFAULT` avant leur utilisation.

# À retenir

Les contraintes constituent le premier niveau de protection des données. 
Elles permettent d'empêcher l'enregistrement de données incohérentes sans intervention de l'application.

Les contraintes les plus utilisées sont :

- **PRIMARY KEY** pour identifier les enregistrements ;
- **FOREIGN KEY** pour assurer les relations entre les tables ;
- **NOT NULL** pour imposer une valeur ;
- **CHECK** pour contrôler les données ;
- **UNIQUE** pour garantir l'unicité.

Lorsque les contraintes SQL ne suffisent plus à exprimer une règle métier complexe, il est nécessaire de recourir aux **déclencheurs**, aux **procédures stockées** ou aux **transactions**.