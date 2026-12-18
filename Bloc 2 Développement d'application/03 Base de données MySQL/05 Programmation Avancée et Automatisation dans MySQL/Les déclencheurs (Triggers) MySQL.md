
## 1. Définition et rôle d'un déclencheur

Un **trigger** (ou déclencheur) est un traitement SQL exécuté automatiquement lorsqu'une opération de modification est réalisée sur une table.

Contrairement à une procédure stockée qui doit être appelée explicitement avec l'instruction `CALL`, un déclencheur est exécuté automatiquement par le système de gestion de base de données.

Les opérations pouvant déclencher un trigger sont :

- `INSERT` : ajout d'un enregistrement
- `UPDATE` : modification d'un enregistrement
- `DELETE` : suppression d'un enregistrement

Un déclencheur permet notamment de :

- contrôler les données avant leur enregistrement ;
- appliquer des règles métier complexes ;
- maintenir automatiquement des données calculées ;
- historiser les modifications ;
- empêcher certaines opérations interdites.

Exemple :

Lorsqu'un client est supprimé, un trigger peut automatiquement déplacer ses informations dans une table d'archive avant la suppression.

<div style="border: 1px solid #4a90e2; background-color: #eef6ff; padding: 12px; border-radius: 8px; color: #2874a6;">
<strong>À retenir</strong><br>
La base de données utilise les contraintes natives pour garantir l'intégrité structurelle et les triggers uniquement pour les règles qui nécessitent un comportement dynamique ou une comparaison avec l'ancienne ligne.
</div>


Un déclencheur doit donc éviter de contrôler ce que les contraintes (clé primaire, unicité,  clé étrangère, check, domaine) ou tout simplement le type de la données font déjà 

Une exception tolérée réside dans la volonté de intercepter une erreur technique pour la substituer par un message fonctionnel explicite à destination de l'utilisateur final.

Rappel : avec MySQL : les expressions `CHECK` doivent utiliser des fonctions déterministes, et `CURRENT_DATE` est dépendant du moment où l'expression est évaluée.
# 2. Caractéristiques des triggers MySQL

Sous MySQL, un déclencheur possède les caractéristiques suivantes :

| Caractéristique    | Description                                                                  |
| ------------------ | ---------------------------------------------------------------------------- |
| Association        | Un trigger est associé à une seule table                                     |
| Opération          | Un trigger concerne une seule opération (`INSERT`, `UPDATE` ou `DELETE`)     |
| Moment d'exécution | Il peut être exécuté **avant** (`BEFORE`) ou **après** (`AFTER`) l'opération |
| Traitement         | Il traite les lignes une par une avec `FOR EACH ROW`                         |
| Transaction        | Il est exécuté dans la même transaction que l'opération déclencheuse         |
| Transaction SQL    | Il ne peut pas utiliser `COMMIT`, `ROLLBACK` ou `SAVEPOINT`                  |
| Accès à la table   | Il ne peut pas modifier directement la table qui l'a déclenché               |
Il est très important de bien comprendre dans quel ordre s'exécutent les différents contrôles mise en place lors des opérations de mise à jour des données

[ Requête SQL : INSERT / UPDATE / DELETE ]
       ▼
 1.  Analyse syntaxique, sémantique & VERROUILLAGE
       ▼
 2.   Vérification du Type de Données & Format 
       (Ex: est-ce un int ? est-ce qu'un VARCHAR(20) ne dépasse pas 20 caractères ?,  pour une date : format valide, existence calendaire réelle )
       Si le type est invalide ➔ Erreur immédiate (Arrêt)
       ▼
 3.  **Déclencheurs BEFORE** (BEFORE INSERT / UPDATE / DELETE)
       (Accès à NEW pour INSERT/UPDATE, OLD pour UPDATE/DELETE. Possibilité de modifier NEW)
       Si le trigger lance un SIGNAL SQLSTATE ➔ Annulation immédiate
       ▼
 4.  Contraintes Natives de Structure (NOT NULL, UNIQUE, FOREIGN KEY, CHECK)
       (Vérification globale de la cohérence de la table)
       Si une contrainte échoue ➔ Rollback immédiat
       ▼
 5.  Écriture / Modification effective dans la base de données
       ▼
 6.  **Déclencheurs AFTER** (AFTER INSERT / UPDATE / DELETE)
       (En lecture seule, idéal pour l'historisation, les logs ou les statistiques)
         Ne peut plus modifier l'enregistrement concerné et donc modifier NEW et OLD
         Il a par contre parfaitement le droit d'écrire et de modifier des données dans **d'autres tables** ou d'autres enregistrements.    
      ▼ 
7.  Fin de transaction (COMMIT ou ROLLBACK) 
       ▼ 
8.  DÉVERROUILLAGE (Libération des verrous de lignes/tables)


<div style="border: 1px solid #dc7777; background-color: #fdeeee; padding: 12px; border-radius: 8px; color: #c0392b;">
<strong>Important</strong><br>
Il est aussi très important de prendre en compte l'impossibilité pour un trigger attaché à une table X d'exécuter une requête de mise à jour (insert, update ou delete) sur cette même table X
</div>

# 3. Création et gestion d'un déclencheur

## 3.1 Syntaxe générale

La création d'un déclencheur utilise l'instruction `CREATE TRIGGER`.

```sql
CREATE TRIGGER nomTrigger
BEFORE | AFTER
INSERT | UPDATE | DELETE
ON nomTable
FOR EACH ROW
BEGIN
    instruction SQL;
END;
```
## Signification des éléments

|Élément|Rôle|
|---|---|
|`nomTrigger`|Nom du déclencheur|
|`BEFORE`|Exécution avant l'opération|
|`AFTER`|Exécution après l'opération|
|`INSERT`|Déclenché lors d'un ajout|
|`UPDATE`|Déclenché lors d'une modification|
|`DELETE`|Déclenché lors d'une suppression|
|`FOR EACH ROW`|Traitement de chaque ligne concernée|
|`BEGIN END`|Bloc d'instructions multiples|

<div style="border: 1px solid #4a90e2; background-color: #eef6ff; padding: 12px; border-radius: 8px; color: #2874a6;">
<strong>À retenir</strong><br>
Un trigger `BEFORE` est utilisé pour :
<br><span style="margin-left:15px">   - contrôler une donnée ;</span>
<br><span style="margin-left:15px">   - modifier une valeur avant insertion ;</span>
<br><span style="margin-left:15px">   - empêcher une opération.</span>
<br>Un trigger `AFTER` est utilisé pour :
<br><span style="margin-left:15px">   - mettre à jour une autre table ;</span>
<br> <span style="margin-left:15px">  - enregistrer une trace ;</span>
<br><span style="margin-left:15px">   - maintenir des compteurs.</span>
</div>

**Il est tout à fait possible d'avoir plusieurs triggers** sur la même table, pour le même moment (`BEFORE` / `AFTER`) et le même événement (`INSERT`, `UPDATE`, `DELETE`).

Dans ce cas MySQL les exécute dans **l'ordre de création** mais il est possible de définir l'ordre d'exécution en utilisant les mots clés `FOLLOWS` ou `PRECEDES` lors du `CREATE TRIGGER` pour imposer l'enchaînement :

```sql
create trigger avantReductionCapaciteCourse 
before update on course 
for each row 
begin
 if new.nbMaxParticipant < new.nbParticipant then 
     SIGNAL sqlstate '45000' 
     set message_text = 'Impossible de réduire la capacité maximale en dessous du nombre d''inscrits actuels'; 
  end if; 
end;

create trigger avantReductionCapaciteCourse
before update on course
for each row
follows avantModificationCourse
begin
    if new.nbMaxParticipant < new.nbParticipant then
        SIGNAL sqlstate '45000'
            set message_text = 'Impossible de réduire la capacité maximale en dessous du nombre d''inscrits actuels';
    end if;
end;
```

Même si MySQL autorise plusieurs triggers sur le même événement et la même tablen  **les regrouper dans un seul trigger** reste souvent plus simple à lire et à maintenir 

``` Mysql
create trigger avantModificationCourse before update on course
for each row
begin
    if old.nbParticipant < new.nbParticipant and new.nbParticipant > new.nbMaxParticipant then
        SIGNAL sqlstate '45000'
            set message_text = 'L''inscription est refusée faute de places disponibles';
    elseif old.nbMaxParticipant > new.nbMaxParticipant and new.nbMaxParticipant < new.nbParticipant then
        SIGNAL sqlstate '45000'
            set message_text = 'Impossible de réduire la capacité maximale en dessous du nombre d''inscrits actuels';
    end if;
end;

```

## 3.2 Utilisation du DELIMITER

Comme un trigger contient souvent plusieurs instructions SQL terminées par `;`, il faut modifier temporairement le séparateur d'instructions.

Par convention, on utilise généralement `$$`.

```sql
DELIMITER $$

CREATE TRIGGER avantAjoutClient
BEFORE INSERT ON client
FOR EACH ROW
BEGIN
    SET NEW.dateCreation = NOW();
END $$

DELIMITER ;
```

Dans certains environnements comme **DataGrip** ou **PhpStorm**, l'utilisation de `DELIMITER` n'est pas nécessaire.
# 4. Suppression et consultation des déclencheurs

## 4.1 Suppression d'un trigger

Syntaxe :

```sql
DROP TRIGGER [IF EXISTS] nomTrigger;
```

Exemple :  DROP TRIGGER IF EXISTS avantAjoutClient;

## 4.2 Liste des triggers

Pour afficher les déclencheurs existants :

```sql
SHOW TRIGGERS;
```

Ou filtrer sur une table :

```sql
SHOW TRIGGERS LIKE 'client';
```

# 5. Accès aux valeurs avec NEW et OLD

Lorsqu'un trigger est exécuté, MySQL met à disposition deux structures particulières :

- `NEW`
- `OLD`

Elles permettent d'accéder aux valeurs de l'enregistrement concerné.
# 5.1 La structure NEW

`NEW` représente les nouvelles valeurs.

Elle est utilisable pour :
- `INSERT`
- `UPDATE`

Exemple :

```sql
CREATE TRIGGER avantAjoutProduit
BEFORE INSERT ON produit
FOR EACH ROW
BEGIN
    SET NEW.dateCreation = NOW();
END;
```

Avant l'ajout du produit, la date est automatiquement renseignée.
## Modification d'une valeur avec NEW

Dans un trigger `BEFORE INSERT` ou `BEFORE UPDATE`, il est possible de modifier une valeur :

```sql
SET NEW.nom = UPPER(NEW.nom);
```

Exemple :

```sql
CREATE TRIGGER majNomClient
BEFORE INSERT ON client
FOR EACH ROW
BEGIN
    SET NEW.nom = UPPER(NEW.nom);
END;
```

Le nom sera enregistré en majuscule.
# 5.2 La structure OLD

`OLD` représente les anciennes valeurs.

Elle est utilisable pour :
- `DELETE`
- `UPDATE`

Elle est accessible uniquement en lecture.

Exemple :

```sql
CREATE TRIGGER archiveSuppressionClient
BEFORE DELETE ON client
FOR EACH ROW
BEGIN
    INSERT INTO client_archive(id, nom)
    VALUES(OLD.id, OLD.nom);
END;
```

L'ancien enregistrement est sauvegardé avant suppression.
# 6. L'instruction SIGNAL

L'instruction `SIGNAL` permet de provoquer volontairement une erreur et d'annuler l'opération en cours.

Syntaxe :

```sql
SIGNAL SQLSTATE '45000'
SET MESSAGE_TEXT = 'Message d''erreur';
```

Exemple :

```sql
CREATE TRIGGER controleAge
BEFORE INSERT ON client
FOR EACH ROW
BEGIN
    IF NEW.age < 18 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Le client doit être majeur';
    END IF;
END;
```

Résultat :
- l'ajout est annulé ;
- une erreur est renvoyée à l'application.

<div style="border: 1px solid #dc7777; background-color: #fdeeee; padding: 12px; border-radius: 8px; color: #c0392b;">
<strong>Important</strong><br>
Dans MySQL, `message_text` est limité à 128 caractères.
</div>

# 9. Quelques exemples d'utilisation

Les triggers sont souvent utilisés pour conserver un historique des opérations.
## 9.1 Historisation des modifications

Exemple :  Table : client( id, nom, modifieLe, modifiePar)

Objectif du trigger : conserser toute trace de modification d'un enregistrement (quand et qui)

```sql
CREATE TRIGGER avantModificationClient
BEFORE UPDATE ON client
FOR EACH ROW
BEGIN
    SET NEW.modifieLe = NOW();
    SET NEW.modifiePar = CURRENT_USER();
END;
```

Chaque modification est automatiquement datée.
## 9.2 Archivage des suppressions

Création d'une table d'archive :

```sql
CREATE TABLE clientArchive(
 id INT,
 nom VARCHAR(30),
 supprimeLe DATETIME,
 supprimePar VARCHAR(100)
);
```

Trigger : tout client supprimé est automatiquement archivé dans la table clientArchive

```sql
CREATE TRIGGER archiveClient
BEFORE DELETE ON client
FOR EACH ROW
BEGIN
    INSERT INTO clientArchive
    VALUES( OLD.id, OLD.nom,  NOW(), CURRENT_USER() );
END;
```

## 9.3  Interdire toute modification d'une table

Un déclencheur `BEFORE` peut empêcher une opération en générant volontairement une erreur avec `SIGNAL`.

Exemple : une table historique ne doit jamais être modifiée.

```sql
CREATE TRIGGER interdictionModificationHistorique
BEFORE UPDATE ON historique
FOR EACH ROW
BEGIN
    SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'Modification interdite sur cette table';
END;
```

Toute tentative de modification provoquera une erreur.

## 9.4 Interdire la modification d'une colonne

Certaines colonnes ne doivent jamais être modifiées, comme un identifiant par exemple.

Trigger :

```sql
CREATE TRIGGER controleModificationId
BEFORE UPDATE ON client
FOR EACH ROW
BEGIN
    IF NOT (OLD.id <=> NEW.id) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'L''identifiant ne peut pas être modifié';
    END IF;
END;
```


<div style="border: 1px solid #58a878; background-color: #eaf6ee; padding: 12px; border-radius: 8px; color: #25804b;">
<strong>Bonne pratique</strong><br>
L'opérateur <= aussi appelé _Equal NULL-safe permet une comparaison sécurisée avec les NULL <br>
à défaut il faudrait vérifier préalablement si la valeur est null avec `IS NULL` / `IS NOT NULL`.
</div>

En SQL standard, les opérateurs de comparaison classiques (`=`, `<>`, `!=`) échouent dès qu'ils touchent à une valeur `NULL`.

- Si `OLD.id` ou `NEW.id` valait `NULL`, l'expression `NEW.id <> OLD.id` évaluerait à `NULL` (et non à `VRAI`), ce qui ferait **ignorer la condition** par le `IF` et laisserait passer la modification par erreur.
    
- Même si l'identifiant (`id`) d'une table est généralement une clé primaire et donc `NOT NULL`, utiliser l'opérateur sécurisé `<=>` est une **bonne pratique robuste** à systématiser pour tous vos triggers (notamment sur des champs qui peuvent accepter des `NULL`).

Comment fonctionne l'opérateur `<=>` ?

- `A <=> B` retourne `1` (VRAI) si `A` et `B` sont égaux, **ou** si les deux sont `NULL`. Il retourne `0` (FAUX) si les valeurs sont différentes.
    
- Pour détecter un **changement** (une modification), on cherche l'inverse de l'égalité sécurisée, soit : **`NOT (NEW.id <=> OLD.id)`**.
    
    - Si l'ancien et le nouvel ID sont identiques (ou tous deux `NULL`), l'expression vaut `0` (le `IF` ne se déclenche pas).
        
    - S'ils sont différents, l'expression vaut `1` (le `IF` déclenche le `SIGNAL` d'erreur).

# 9.5 Contrainte entre deux tables

Certaines règles métiers nécessitent de vérifier deux tables.

Exemple : Un salarié peut être :
- soit un contremaître ;
- soit un installateur.

Il ne peut pas appartenir aux deux tables.

Tables :

```
Contremaitre(id)
Installateur(id)
```

Trigger sur Contremaitre :

```sql
CREATE TRIGGER controleContremaitre
BEFORE INSERT ON contremaitre
FOR EACH ROW
BEGIN
    IF EXISTS(SELECT 1 FROM installateur WHERE id = NEW.id) THEN
        SIGNAL SQLSTATE '45000'
          SET MESSAGE_TEXT='Violation de la contrainte d''exclusion';
    END IF;
END;
```

Un trigger équivalent doit être créé sur `installateur`.

Exemple : une commande client ne peut pas dépasser le montant du plafond accordé au client

Tables :

```
Commande(id,idClient, montant)

Client(id, plafond)
```

Règle : Commande.montant <= Client.plafond

Trigger :

```sql
CREATE TRIGGER controlePlafond
BEFORE INSERT ON commande
FOR EACH ROW
BEGIN
    IF EXISTS(SELECT 1 FROM client WHERE client.id = NEW.idClient AND NEW.montant > client.plafond) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT='Plafond dépassé';
    END IF;
END;
```

La règle doit également être contrôlée lorsque le plafond du client change.

```sql
CREATE TRIGGER controleModificationPlafond
BEFORE UPDATE ON client
FOR EACH ROW
BEGIN
    IF EXISTS(SELECT 1 FROM commande WHERE commande.idClient = NEW.id AND commande.montant > NEW.plafond) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT='Nouveau plafond insuffisant';
    END IF;
END;
```

# 9.6. Maintien automatique des champs calculés

Les triggers permettent de maintenir automatiquement des valeurs calculées.

Exemple : Champ calculé de type COUNT

Tables :

```
Classe(id,libelle, nbEleves)

Eleve(id,nom,idClasse)
```

Le champ `nbEleves` contient le nombre d'élèves d'une classe.

 Ajout d'un élève

```sql
CREATE TRIGGER apresAjoutEleve
AFTER INSERT ON eleve
FOR EACH ROW
BEGIN
    UPDATE classe
    SET nbEleves = nbEleves + 1
    WHERE id = NEW.idClasse;
END;
```

 Suppression d'un élève

```sql
CREATE TRIGGER apresSuppressionEleve
AFTER DELETE ON eleve
FOR EACH ROW
BEGIN
    UPDATE classe
    SET nbEleves = nbEleves - 1
    WHERE id = OLD.idClasse;
END;
```

## Modification d'un élève

Si l'élève change de classe :

```sql
CREATE TRIGGER apresModificationEleve
AFTER UPDATE ON eleve
FOR EACH ROW
BEGIN
    IF NEW.idClasse <> OLD.idClasse THEN
        UPDATE classe
        SET nbEleves = nbEleves + 1
        WHERE id = NEW.idClasse;

        UPDATE classe
        SET nbEleves = nbEleves - 1
        WHERE id = OLD.idClasse;
    END IF;
END;
```

Exemple :  On souhaite conserver le total d'une facture sans recalculer systématiquement :

```sql
SELECT SUM(montant)
FROM detailFacture
WHERE idFacture = 1;
```

On utilise alors un champ calculé :

```
Facture(id, dateFacture, total)

DetailFacture(idFacture,idProduit, quantite, montant)
```

Le champ `Facture.total` représente  la somme des montants des détails associés

Lorsqu'une ligne est ajoutée dans `DetailFacture`, le total doit être augmenté.

```sql
CREATE TRIGGER ajoutDetailFacture
AFTER INSERT ON detailFacture
FOR EACH ROW
BEGIN
    UPDATE facture
    SET total = total + NEW.montant
    WHERE id = NEW.idFacture;
END;
```

Lorsqu'une ligne est supprimée, son montant doit être retiré.

```sql
CREATE TRIGGER suppressionDetailFacture
AFTER DELETE ON detailFacture
FOR EACH ROW
BEGIN
    UPDATE facture
    SET total = total - OLD.montant
    WHERE id = OLD.idFacture;
END;
```

 Après la modification d'un enregistrement de la table detail

Lors d'une modification, plusieurs cas sont possibles :

- le détail reste sur la même facture ;
- le détail change de facture.

```sql
CREATE TRIGGER modificationDetailFacture
AFTER UPDATE ON detailFacture
FOR EACH ROW
BEGIN
    IF NEW.idFacture <> OLD.idFacture THEN
        UPDATE facture
        SET total = total + NEW.montant
        WHERE id = NEW.idFacture;

        UPDATE facture
        SET total = total - OLD.montant
        WHERE id = OLD.idFacture;
    ELSE
        UPDATE facture
        SET total = total + NEW.montant - OLD.montant
        WHERE id = NEW.idFacture;
    END IF;
END;
```

Il est souvent plus simple d'interdire la modification sur la clé primaire de la table détail, s'il faut modifier un produit dans une facture on le supprime et on en ajoute le nouveau, c'est beaucoup plus simple
# 10. Comment protéger un champ calculé


Un champ calculé maintenu par trigger ne devrait normalement jamais être modifié directement par un utilisateur.

Exemple : Classe(id, libelle, nbEleves)

Le champ nbEleves est calculé automatiquement.

Il faut empêcher : sa modification et même son initialisation lors d'un ajout

Lorsque vous dénormalisez une base de données en stockant un champ calculé (comme `nbEleves` ou `total`) pour des raisons de performance, vous créez une faille :
- N'importe quel utilisateur ou script maladroit peut exécuter un `UPDATE classe SET nbEleves = 999` directement en SQL.
- Cela désynchronise immédiatement la base de données (le champ ne reflète plus la réalité des tables enfants).

Définir un trigger qui interdirait la modification est un non-sens total, car cette interdiction va s'appliquer aussi sur le trigger chargé de gérer le champ calculé.

La première solution consiste à limiter les droits SQL.

Exemple :

```sql
GRANT UPDATE(libelle) ON maBase.classe TO utilisateur@serveur;
```

L'utilisateur ne peut modifier que le libellé

Malheureusement pour être totalement hermétique, il faudrait  limiter le droit à tous les utilisateurs

La seconde solution repose sur une astuce très ingénieuse souvent qualifiée de "hack" ou de bonne pratique de contournement) que l'on a déjà mis en œuvre pour contourner certaines règle de contrôles.
Il s'agit tout simplement d'utiliser une variable de session que seul le trigger définit et initialise. Cela joue ici en fait le rôle de jeton d'autorisation pour réaliser l'opération

Lorsqu'un trigger modifie le champ :

```
SET @autorisationTrigger = 1;
```

Puis :

```
SET @autorisationTrigger = NULL;
```


Trigger de protection :

```sql
CREATE TRIGGER protectionNbEleves
BEFORE UPDATE ON classe
FOR EACH ROW
BEGIN

    IF NEW.nbEleves <> OLD.nbEleves
       AND (@autorisationTrigger IS NULL OR @autorisationTrigger <> 1) THEN
        SIGNAL SQLSTATE '45000'
	        SET MESSAGE_TEXT='Modification interdite du champ calculé';
    END IF;
END;
```

# 11. Récupération des messages d'erreur 'Signal' dans une application cliente

Lorsqu'un trigger utilise :

```Sql
SIGNAL SQLSTATE '45000'
```

une erreur est envoyée au programme appelant.

Cette erreur doit être récupérée avec le mécanisme de gestion des exceptions du langage utilisé.

Exemple en PHP

Insertion :

```php
$sql = " INSERT INTO course(dateCourse, nomCourse, distance) VALUES(:dateCourse, :nomCourse, :distance)";

$curseur = $db->prepare($sql);
try {
    $curseur->execute();
}
catch(Exception $e)
{
    echo $e->getMessage();
}
```

Exemple de valeur dans $e->getMessage() : SQLSTATE[45000]: Le format de la donnée est incorrect

Exemple en C\#

L'appel SQL doit être placé dans un bloc `try / catch`.

```C#
try
{
    MySqlCommand cmd = new MySqlCommand(requete, connexion);
    cmd.ExecuteNonQuery();
}
catch(MySqlException e)
{
    Console.WriteLine(e.Message);
}
```

# 12. Avantages des triggers

Les règles sont exécutées automatiquement.

Les contrôles sont stockés dans la base.

- toutes les applications utilisent les mêmes règles ;
- moins de duplication de code.

 La sécurité est renforcée, un trigger pouvant empêcher :
- des modifications interdites ;
- des incohérences ;
- des suppressions dangereuses.

Les données restent valides même si plusieurs applications utilisent la base.
# 13. Limites des triggers

Manque de visibilité : Le développeur peut oublier qu'une action déclenche automatiquement d'autres traitements.

Difficulté de maintenance :  Une grande quantité de triggers peut rendre une base difficile à comprendre.

Risque de boucle infinie : un ajout peut déclencher un trigger qui déclenche une autre ajout déclenchant lui même un autre trigger qui déclenche un ajout sur  la table initiale

Les triggers ne sont pas totalement portables.

Un trigger MySQL peut nécessiter une adaptation sous :
- PostgreSQL ;
- SQL Server ;
- Oracle.
# 14. Comparaison : contrainte, procédure et trigger

| Élément           | Déclenchement               | Utilisation                   |
| ----------------- | --------------------------- | ----------------------------- |
| Contrainte        | Automatique par le SGBD     | Règles simples d'intégrité    |
| Procédure stockée | Appel explicite             | Traitements complexes         |
| Fonction stockée  | Appel dans une requête      | Calcul d'une valeur           |
| Trigger           | Automatique après événement | Contrôles et synchronisations |

# 15 Synthèse sur l'utilisation d'un trigger

Les triggers `BEFORE` sont utiles pour alimenter automatiquement des champs calculés ou dérivés d'autres colonnes, vérifier des règles d'intégrité portant sur plusieurs champs (quand une simple contrainte `CHECK` ne suffit pas), protéger certains champs contre la modification, ou encore bloquer la modification ou la suppression de lignes selon leur état.

Les triggers `AFTER` (`AFTER INSERT`, `AFTER UPDATE`, `AFTER DELETE`) s'exécutent une fois la ligne validée et écrite en base, ce qui permet d'agir sur d'autres tables sans risquer de modifier la ligne courante : ils sont particulièrement adaptés pour tenir un journal d'audit ou un historique des opérations, mettre à jour des compteurs ou agrégats dans des tables annexes, ou synchroniser des données dérivées vers d'autres tables.

|**Critère**|**Trigger BEFORE**|**Trigger AFTER**|
|---|---|---|
|**Moment d'exécution**|**Avant** l'écriture ou la modification de la ligne en base (`BEFORE INSERT`, `BEFORE UPDATE`, `BEFORE DELETE`).|**Après** l'écriture ou la modification de la ligne en base (`AFTER INSERT`, `AFTER UPDATE`, `AFTER DELETE`).|
|**Modification de `NEW`**|**Possible** (`SET NEW.colonne = ...`) avant que la valeur ne soit enregistrée.|**Impossible** : la ligne est déjà écrite (`NEW` est en lecture seule).|
|**Accès à `OLD`**|Disponible pour `UPDATE` et `DELETE` (en lecture seule).|Disponible pour `UPDATE` et `DELETE` (en lecture seule).|
|**Annulation de l'opération**|**Idéal** : permet de bloquer l'action (`SIGNAL SQLSTATE`) avant toute écriture sur la ligne.|**À éviter** : la ligne a déjà été traitée ; une erreur annule la transaction en cours mais pas l'écriture déjà préparée.|
|**Cas d'usage principaux**|- Calculer ou compléter un champ de la même ligne<br><br>  <br><br>- Vérifier une règle multi-colonnes<br><br>  <br><br>- Protéger un champ ou bloquer une modification/suppression selon l'état|- Alimenter une table d'audit ou d'historique<br><br>  <br><br>- Mettre à jour un compteur ou un agrégat dans une autre table<br><br>  <br><br>- Synchroniser des données vers une table annexe|

### Repère rapide pour choisir

- Besoin de **transformer la ligne avant qu'elle soit enregistrée** ou de **bloquer l'opération en amont** $\rightarrow$ **`BEFORE`**.
    
- Besoin de **réagir à une écriture déjà effectuée** (journaliser, compter, propager vers une autre table) $\rightarrow$ **`AFTER`**.