## 1. Présentation

L'interface générique `IEnumerable<T>` représente une séquence d'éléments de type `T` pouvant être parcourue. Elle est définie dans l'espace de noms `System.Collections.Generic`.

Elle constitue la base du parcours des collections en C# et est notamment utilisée par LINQ.

- Elle permet de parcourir une collection avec `foreach`.
- Elle ne définit aucune méthode permettant d'ajouter ou de supprimer des éléments.
- Elle ne donne pas accès aux éléments par index (`[]`).
- Elle peut représenter une collection stockée en mémoire ou une séquence générée progressivement.
- Elle est implémentée notamment par `List<T>`, `T[]`, `HashSet<T>` et `Dictionary<TKey, TValue>` (pour ses éléments de type `KeyValuePair<TKey, TValue>`).

> **À retenir** : `IEnumerable<T>` définit un contrat de parcours, et non une structure de stockage. Une variable de type `IEnumerable<T>` peut donc référencer une `List<T>`, un tableau ou le résultat d'une requête LINQ.

🔗 [Documentation officielle Microsoft](https://learn.microsoft.com/fr-fr/dotnet/api/system.collections.generic.ienumerable-1)

### 1.1. Déclaration



```C#
IEnumerable<Etudiant> lesEtudiants;
```

Cette déclaration crée une variable capable de référencer n'importe quel objet implémentant `IEnumerable<Etudiant>`.

Exemples :

```C#
// Depuis une List
List<Etudiant> liste = new();
IEnumerable<Etudiant> collection = liste;

// Depuis un tableau
Etudiant[] tableau = new Etudiant[10];
IEnumerable<Etudiant> collection2 = tableau;

// Depuis une requête LINQ
IEnumerable<Etudiant> collection3 = liste.Where(e => e.Option == "SLAM");
```

## 2. Les membres de l'interface

Contrairement à `List<T>`, `IEnumerable<T>` possède très peu de membres.

### 2.1. Méthodes

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`GetEnumerator()`|`IEnumerator<T>`|Retourne un énumérateur permettant de parcourir la séquence.|

`GetEnumerator()` est généralement appelé automatiquement par la boucle `foreach`. Il n'est donc pas nécessaire de l'appeler manuellement dans les situations courantes.

### 2.2. Propriétés

`IEnumerable<T>` ne définit aucune propriété.

En particulier, elle ne possède pas :

- `Count` : nombre d'éléments.
- `Capacity` : capacité de stockage.
- `Item[]` : accès à un élément par index.

Pour obtenir le nombre d'éléments, on utilise une méthode LINQ :

```C#
int nombre = lesEtudiants.Count();
```

> **Attention** : `Count()` est une méthode d'extension LINQ et non une propriété de `IEnumerable<T>`. Elle peut parcourir toute la séquence pour compter ses éléments.

## 3. L'interface `IEnumerator<T>` et le parcours

`IEnumerable<T>` s'appuie sur une autre interface : `IEnumerator<T>`.

Cette dernière représente un énumérateur qui permet de parcourir les éléments un par un.

### 3.1. Les membres de `IEnumerator<T>`

|**Membre**|**Type**|**Rôle**|
|---|---|---|
|`Current`|`T`|Retourne l'élément actuellement parcouru.|
|`MoveNext()`|`bool`|Passe à l'élément suivant. Retourne `false` lorsqu'il n'y a plus d'éléments.|
|`Reset()`|`void`|Réinitialise l'énumérateur lorsque l'implémentation le prend en charge.|

L'interface hérite également de `IDisposable`, ce qui permet de libérer les ressources associées à l'énumération.

### 3.2. Fonctionnement d'un parcours

```C#
IEnumerable<Etudiant> lesEtudiants = new List<Etudiant>();

IEnumerator<Etudiant> enumerateur = lesEtudiants.GetEnumerator();

while (enumerateur.MoveNext()) {
    Etudiant etudiant = enumerateur.Current;
    Console.WriteLine(etudiant);
}

enumerateur.Dispose();
```

La boucle `foreach` réalise automatiquement ce travail :

```C#
foreach (Etudiant etudiant in lesEtudiants) {
    Console.WriteLine(etudiant);
}
```

> **À retenir** : `IEnumerable<T>` fournit un énumérateur, tandis que `IEnumerator<T>` permet d'avancer dans la séquence et de récupérer chaque élément.

## 4. Différence entre `IEnumerable<T>` et `List<T>`

Cette distinction est essentielle en programmation orientée objet.

|**Critère**|`IEnumerable<T>`|`List<T>`|
|---|---|---|
|Nature|Interface|Classe|
|Stockage|Ne définit pas de stockage|Tableau dynamique interne|
|Parcours `foreach`|Oui|Oui|
|Accès par index `[]`|Non|Oui|
|Nombre d'éléments|`Count()` (LINQ)|`Count` (propriété)|
|Ajout `Add()`|Non|Oui|
|Suppression `Remove()`|Non|Oui|
|Tri interne `Sort()`|Non|Oui|
|Filtrage LINQ|Oui|Oui|
|Utilisation|Parcours et exposition d'une séquence|Stockage et modification des éléments|

### 4.1. Exemple de différence

```C#
List<Etudiant> liste = new();

// Modification possible
liste.Add(new Etudiant("DUPONT", "Jean", "SLAM"));

// Accès par index
Etudiant premier = liste[0];

// Conversion implicite vers IEnumerable
IEnumerable<Etudiant> collection = liste;

// Parcours possible
foreach (Etudiant e in collection) {
    Console.WriteLine(e);
}

// Impossible : collection.Add(...);
// Impossible : collection[0];
```

La conversion de `List<T>` vers `IEnumerable<T>` est implicite, car `List<T>` implémente cette interface.

### 4.2. Pourquoi utiliser `IEnumerable<T>` ?

Il est préférable d'utiliser `IEnumerable<T>` comme type de retour lorsqu'une méthode doit simplement fournir une séquence d'éléments à parcourir.

```C#
public IEnumerable<Etudiant> GetEtudiants() {
    return lesEtudiants;
}
```

Avantages :

- Réduit le couplage avec une classe particulière.
- Permet de changer la structure interne sans modifier les utilisateurs de la méthode.
- Évite d'exposer directement les méthodes de modification de `List<T>`.
- Permet de retourner directement le résultat d'une requête LINQ.

> **Attention** : retourner `IEnumerable<T>` ne garantit pas une collection immuable. Si la méthode retourne directement une `List<T>`, un appelant peut parfois la reconvertir en `List<T>` et la modifier. Pour une véritable protection contre les modifications, utiliser `IReadOnlyList<T>`, `ReadOnlyCollection<T>` ou une copie indépendante selon le besoin.

## 5. Principales méthodes d'extension LINQ

LINQ (Language Integrated Query) fournit de nombreuses méthodes d'extension utilisables sur les objets implémentant `IEnumerable<T>`.

Ces méthodes se trouvent principalement dans l'espace de noms `System.Linq`.

### 5.1. Filtrage

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`Where(condition)`|`IEnumerable<T>`|Retourne les éléments vérifiant une condition.|
|`OfType<T>()`|`IEnumerable<T>`|Sélectionne les éléments compatibles avec le type `T`.|

Exemple :

```C#
// Récupère les étudiants en SLAM
IEnumerable<Etudiant> lesSLAM =
    lesEtudiants.Where(e => e.Option == "SLAM");
```

### 5.2. Projection et transformation

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`Select(expression)`|`IEnumerable<TResult>`|Transforme chaque élément en une nouvelle valeur.|
|`SelectMany(expression)`|`IEnumerable<TResult>`|Rassemble les éléments de plusieurs collections en une seule séquence.|

Exemples :

```C#
// Récupère uniquement les noms des étudiants
IEnumerable<string> noms =
    lesEtudiants.Select(e => e.Nom);

// Récupère tous les articles de tous les rayons
IEnumerable<Article> articles =
    lesRayons.SelectMany(r => r.LesArticles);
```

**Différence entre Select et SelectMany :**

```C#
// Select : conserve une collection par rayon
IEnumerable<IEnumerable<Article>> collections =
    lesRayons.Select(r => r.LesArticles);

// SelectMany : rassemble tous les articles
IEnumerable<Article> tousLesArticles =
    lesRayons.SelectMany(r => r.LesArticles);
```

### 5.3. Tri

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`OrderBy(critere)`|`IOrderedEnumerable<T>`|Trie par ordre croissant.|
|`OrderByDescending(critere)`|`IOrderedEnumerable<T>`|Trie par ordre décroissant.|
|`ThenBy(critere)`|`IOrderedEnumerable<T>`|Ajoute un critère de tri croissant.|
|`ThenByDescending(critere)`|`IOrderedEnumerable<T>`|Ajoute un critère de tri décroissant.|
|`Reverse()`|`IEnumerable<T>`|Inverse l'ordre de la séquence.|

Exemple :

```C#
// Tri par nom puis par prénom
IEnumerable<Etudiant> listeTriee =
    lesEtudiants
        .OrderBy(e => e.Nom)
        .ThenBy(e => e.Prenom);

// Tri décroissant par promotion
IEnumerable<Etudiant> listeDecroissante =
    lesEtudiants.OrderByDescending(e => e.Promotion);
```

> **À retenir** : contrairement à `List<T>.Sort()`, `OrderBy()` ne modifie pas la collection initiale. Il retourne une nouvelle séquence triée.

### 5.4. Recherche

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`First()`|`T`|Retourne le premier élément. Déclenche une exception si la séquence est vide.|
|`FirstOrDefault()`|`T?`|Retourne le premier élément ou la valeur par défaut.|
|`Last()`|`T`|Retourne le dernier élément.|
|`LastOrDefault()`|`T?`|Retourne le dernier élément ou la valeur par défaut.|
|`Single()`|`T`|Retourne l'unique élément. Déclenche une exception si zéro ou plusieurs éléments sont présents.|
|`SingleOrDefault()`|`T?`|Retourne l'unique élément ou la valeur par défaut. Déclenche une exception si plusieurs éléments existent.|
|`ElementAt(index)`|`T`|Retourne l'élément situé à l'index demandé.|
|`ElementAtOrDefault(index)`|`T?`|Retourne l'élément ou la valeur par défaut si l'index est invalide.|

Exemple :

```C#
// Premier étudiant de la collection
Etudiant? premier = lesEtudiants.FirstOrDefault();

// Premier étudiant en SLAM
Etudiant? slam = lesEtudiants.FirstOrDefault(
    e => e.Option == "SLAM"
);
```

### 5.5. Vérification de conditions

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`Any()`|`bool`|Vérifie si la séquence contient au moins un élément.|
|`Any(condition)`|`bool`|Vérifie si au moins un élément satisfait une condition.|
|`All(condition)`|`bool`|Vérifie si tous les éléments satisfont une condition.|
|`Contains(element)`|`bool`|Vérifie si un élément est présent dans la séquence.|

Exemple :

```C#
// Vérifie si la collection contient des étudiants
bool existe = lesEtudiants.Any();

// Vérifie si un étudiant est en SLAM
bool contientSLAM = lesEtudiants.Any(
    e => e.Option == "SLAM"
);

// Vérifie si tous les étudiants sont en SLAM
bool tousSLAM = lesEtudiants.All(
    e => e.Option == "SLAM"
);
```

### 5.6. Agrégation et statistiques

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`Count()`|`int`|Compte les éléments.|
|`Count(condition)`|`int`|Compte les éléments satisfaisant une condition.|
|`LongCount()`|`long`|Compte les éléments avec un résultat de type `long`.|
|`Sum()`|Numérique|Calcule la somme des valeurs.|
|`Average()`|`double`|Calcule la moyenne.|
|`Min()`|Valeur du type|Retourne la valeur minimale.|
|`Max()`|Valeur du type|Retourne la valeur maximale.|
|`Aggregate()`|`TAccumulate`|Réalise une agrégation personnalisée.|

Exemple :

```C#
// Nombre d'étudiants
int nombre = lesEtudiants.Count();

// Nombre d'étudiants en SLAM
int nombreSLAM = lesEtudiants.Count(
    e => e.Option == "SLAM"
);
```

### 5.7. Regroupement

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`GroupBy(critere)`|`IEnumerable<IGrouping<TKey,T>>`|Regroupe les éléments selon une clé.|
|`ToLookup(critere)`|`ILookup<TKey,T>`|Crée une structure de recherche par clé.|

Exemple :

```C#
// Regroupe les étudiants par option
var groupes = lesEtudiants.GroupBy(e => e.Option);

foreach (var groupe in groupes) {
    Console.WriteLine("Option : " + groupe.Key);

    foreach (Etudiant e in groupe) {
        Console.WriteLine(e.Nom);
    }
}
```

### 5.8. Conversion et matérialisation

|**Méthode**|**Type de retour**|**Rôle**|
|---|---|---|
|`ToList()`|`List<T>`|Convertit la séquence en liste.|
|`ToArray()`|`T[]`|Convertit la séquence en tableau.|
|`ToDictionary()`|`Dictionary<TKey,TValue>`|Convertit la séquence en dictionnaire.|
|`Cast<T>()`|`IEnumerable<T>`|Convertit les éléments vers le type `T`.|
|`Distinct()`|`IEnumerable<T>`|Supprime les doublons selon le comparateur utilisé.|
|`Concat()`|`IEnumerable<T>`|Assemble deux séquences à la suite.|
|`Union()`|`IEnumerable<T>`|Réunit deux séquences sans doublons.|
|`Skip(n)`|`IEnumerable<T>`|Ignore les `n` premiers éléments.|
|`Take(n)`|`IEnumerable<T>`|Récupère les `n` premiers éléments.|

Exemple :

```C#
// Conversion en liste
List<Etudiant> liste = lesEtudiants.ToList();

// Conversion en tableau
Etudiant[] tableau = lesEtudiants.ToArray();

// Récupération des 5 premiers étudiants
IEnumerable<Etudiant> cinqPremiers =
    lesEtudiants.Take(5);

// Ignore les 5 premiers étudiants
IEnumerable<Etudiant> suivants =
    lesEtudiants.Skip(5);
```

## 6. Les expressions lambda

Les méthodes LINQ utilisent très souvent des expressions lambda pour définir les conditions et les critères de traitement.

Une expression lambda est une fonction anonyme qui permet d'écrire une opération de manière concise.

### 6.1. Syntaxe générale

```C#
parametre => expression
```

Exemple :

```C#
e => e.Option == "SLAM"
```

Signifie : « Pour un étudiant `e`, vérifier si son option est égale à SLAM. »

### 6.2. Trois façons d'écrire une condition

```C#
// 1. Expression lambda
lesEtudiants.Where(e => e.Option == "SLAM");

// 2. Fonction anonyme
lesEtudiants.Where(delegate (Etudiant e) {
    return e.Option == "SLAM";
});

// 3. Méthode classique
lesEtudiants.Where(estEnSLAM);

private bool estEnSLAM(Etudiant e) {
    return e.Option == "SLAM";
}
```

## 7. Exemples d'utilisation

### 7.1. Parcours complet


```C#
IEnumerable<Etudiant> lesEtudiants = new List<Etudiant>();

foreach (Etudiant e in lesEtudiants) {
    Console.WriteLine(e.Nom);
}
```

### 7.2. Filtrage d'une séquence


```C#
// Récupération des étudiants en SLAM
IEnumerable<Etudiant> lesSLAM =
    lesEtudiants.Where(e => e.Option == "SLAM");
```

### 7.3. Tri d'une séquence

```C#
// Tri par nom et prénom
IEnumerable<Etudiant> listeTriee =
    lesEtudiants
        .OrderBy(e => e.Nom)
        .ThenBy(e => e.Prenom);
```

### 7.4. Recherche d'un élément

```C#
Etudiant? etudiant = lesEtudiants.FirstOrDefault(
    e => e.Nom == "DUPONT"
);
```

### 7.5. Projection d'une collection

```C#
// Récupération uniquement des noms
IEnumerable<string> noms =
    lesEtudiants.Select(e => e.Nom);
```

### 7.6. Combinaison de plusieurs opérations LINQ

```C#
// Étudiants en SLAM, triés par nom
IEnumerable<Etudiant> resultat =
    lesEtudiants
        .Where(e => e.Option == "SLAM")
        .OrderBy(e => e.Nom);
```

### 7.7. Retourner une séquence depuis une méthode

```C#
public IEnumerable<Article> GetLesArticles() {
    return lesRayons
        .SelectMany(rayon => rayon.LesArticles)
        .OrderBy(article => article.Reference);
}
```

Cette méthode :

1. Parcourt tous les rayons.
2. Récupère les articles de chaque rayon avec `SelectMany`.
3. Rassemble tous les articles dans une seule séquence.
4. Trie les articles par référence avec `OrderBy`.
5. Retourne la séquence d'articles.

## 8. Évaluation différée et matérialisation

C'est une notion fondamentale de `IEnumerable<T>` et de LINQ.

### 8.1. Évaluation différée (Deferred Execution)

Certaines méthodes LINQ comme `Where`, `Select`, `SelectMany`, `OrderBy` et `Take` utilisent généralement une évaluation différée.

Cela signifie que la requête n'est pas nécessairement exécutée au moment où elle est déclarée, mais lorsqu'on parcourt le résultat.

```C#
IEnumerable<Etudiant> lesSLAM =
    lesEtudiants.Where(e => e.Option == "SLAM");
```

À ce stade, la requête est construite, mais les éléments ne sont pas encore nécessairement parcourus.

L'exécution intervient lors d'un parcours :

```C#
foreach (Etudiant e in lesSLAM) {
    Console.WriteLine(e.Nom);
}
```

### 8.2. Matérialisation immédiate

Certaines méthodes exécutent immédiatement la requête et stockent son résultat dans une nouvelle collection.

```C#
// Exécution immédiate et création d'une liste
List<Etudiant> lesSLAM =
    lesEtudiants
        .Where(e => e.Option == "SLAM")
        .ToList();
```

Principales méthodes de matérialisation :

- `ToList()`
- `ToArray()`
- `ToDictionary()`
- `ToLookup()`

### 8.3. Différence entre les deux approches

```C#
// Requête différée
IEnumerable<Etudiant> resultat1 =
    lesEtudiants.Where(e => e.Option == "SLAM");

// Copie matérialisée
List<Etudiant> resultat2 =
    lesEtudiants.Where(e => e.Option == "SLAM").ToList();
```

|**Critère**|`IEnumerable<T>`|`ToList()`|
|---|---|---|
|Exécution|Généralement différée pour les opérateurs LINQ concernés|Immédiate|
|Stockage du résultat|Pas nécessairement|Oui|
|Réévaluation|Possible à chaque parcours|Non, le résultat est conservé|
|Modification du résultat|Pas de modification via l'interface|Oui, si le résultat est une `List<T>`|

> **Attention** : l'évaluation différée peut entraîner plusieurs exécutions de la même requête. Utiliser `ToList()` lorsque l'on souhaite figer le résultat à un instant donné.

## 9. Encapsulation et exposition d'une collection

Il est fréquent d'utiliser `IEnumerable<T>` pour exposer les éléments d'une classe sans exposer directement les méthodes de modification de sa liste interne.

```C#
public class Section {

    private List<Etudiant> lesEtudiants = new();

    // Exposition de la collection en lecture seule via IEnumerable
    public IEnumerable<Etudiant> LesEtudiants => lesEtudiants;

    public void AjouterEtudiant(Etudiant e) {
        lesEtudiants.Add(e);
    }
}
```

L'utilisateur de la classe peut parcourir les étudiants :

```C#
foreach (Etudiant e in section.LesEtudiants) {
    Console.WriteLine(e.Nom);
}
```

Mais il ne peut pas directement appeler `Add()` sur la propriété.

**Limite importante :** `IEnumerable<T>` ne garantit pas une véritable protection contre les modifications. Il est possible, selon le type réel retourné, de récupérer ou de convertir la collection sous-jacente.

Pour une exposition en lecture seule plus explicite :

```C#
public IReadOnlyList<Etudiant> LesEtudiants =>
    lesEtudiants.AsReadOnly();
```

## 10. Rendre une classe énumérable

Une classe peut implémenter `IEnumerable<T>` pour permettre de parcourir directement ses objets avec `foreach`.

```C#
public class Section : IEnumerable<Etudiant> {

    private List<Etudiant> lesEtudiants = new();

    public void AjouterEtudiant(Etudiant e) {
        lesEtudiants.Add(e);
    }

    // Énumérateur générique
    public IEnumerator<Etudiant> GetEnumerator() {
        return lesEtudiants.GetEnumerator();
    }

    // Énumérateur non générique
    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }
}
```

Il faut importer :

```C#
using System.Collections;
using System.Collections.Generic;
```

Utilisation :

```C#
Section section = new();

section.AjouterEtudiant(new Etudiant("DUPONT", "Jean", "SLAM"));

foreach (Etudiant e in section) {
    Console.WriteLine(e.Nom);
}
```

La classe `Section` devient directement parcourable, sans avoir besoin d'appeler `section.LesEtudiants`.

### 10.1. Alternative avec `yield return`

Il est également possible d'écrire un itérateur avec `yield return`.

```C#
public class Section : IEnumerable<Etudiant> {

    private List<Etudiant> lesEtudiants = new();

    public IEnumerator<Etudiant> GetEnumerator() {
        foreach (Etudiant e in lesEtudiants) {
            yield return e;
        }
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }
}
```

`yield return` permet de retourner les éléments un par un, sans construire une nouvelle collection.

## 11. Bonnes pratiques et erreurs à éviter

|**Bonne pratique**|**Explication**|
|---|---|
|Utiliser `IEnumerable<T>` en paramètre|Permet d'accepter différentes collections.|
|Utiliser `IEnumerable<T>` en retour|Évite d'imposer une structure de stockage particulière.|
|Utiliser `ToList()` si nécessaire|Permet de matérialiser une requête et de conserver son résultat.|
|Utiliser `Any()` plutôt que `Count() > 0`|Évite de compter tous les éléments uniquement pour vérifier si la séquence est vide.|
|Utiliser `FirstOrDefault()` pour une recherche facultative|Évite une exception lorsque la séquence est vide.|
|Utiliser `IReadOnlyList<T>` pour exposer une liste en lecture seule|Fournit un accès par index et une propriété `Count` sans exposer les opérations de modification.|

### Erreurs fréquentes

```C#
// ERREUR : IEnumerable ne possède pas Add()
IEnumerable<Etudiant> etudiants = new List<Etudiant>();
// etudiants.Add(...); 

// CORRECT : utilisation d'une List pour ajouter
List<Etudiant> etudiants2 = new();
etudiants2.Add(new Etudiant("DUPONT", "Jean", "SLAM"));

// ERREUR : Count est une méthode et non une propriété
// int nombre = etudiants.Count;

// CORRECT
int nombre = etudiants.Count();

// CORRECT : tester si la séquence contient un élément
bool existe = etudiants.Any();
```

## 12. Synthèse : les notions essentielles

|**Notion**|**À retenir**|
|---|---|
|`IEnumerable<T>`|Interface permettant de parcourir une séquence.|
|`IEnumerator<T>`|Objet permettant de parcourir les éléments un par un.|
|`GetEnumerator()`|Fournit un énumérateur.|
|`foreach`|Parcourt automatiquement une séquence.|
|`Select()`|Transforme chaque élément.|
|`SelectMany()`|Aplatie plusieurs collections en une seule séquence.|
|`Where()`|Filtre les éléments.|
|`OrderBy()`|Trie les éléments sans modifier la source.|
|`FirstOrDefault()`|Recherche le premier élément ou retourne la valeur par défaut.|
|`Any()`|Vérifie si au moins un élément existe ou satisfait une condition.|
|`ToList()`|Matérialise une séquence sous forme de liste.|
|Évaluation différée|La requête est généralement exécutée lors du parcours.|

> **Conclusion :** `IEnumerable<T>` est l'interface fondamentale pour manipuler et parcourir des séquences en C#. Elle est particulièrement importante avec LINQ, car elle permet de filtrer, trier, transformer et regrouper des données sans dépendre directement de la classe `List<T>`.