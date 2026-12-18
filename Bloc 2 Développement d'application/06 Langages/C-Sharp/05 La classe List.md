La classe générique `List<T>` (espace de noms `System.Collections.Generic`) représente un **tableau dynamique** typé dont la taille s'adapte automatiquement.

- **Indexation :** L'opérateur `[]` permet d'accéder ou d'affecter un élément par son index (`liste[i]`), en commençant à `0`.
    
- **Gestion mémoire :** `List<T>` s'appuie sur un tableau interne qui redimensionne sa capacité (doublement typique) lorsqu'il est saturé. Instancier `new List<Etudiant>(1000)` évite des réallocations successives sur de grands volumes.
    
- **Sémantique :** Les opérations propres à `List<T>` modifient souvent la collection **en place** (mutation), tandis que les méthodes LINQ produisent généralement une **nouvelle séquence** (exécution différée).
    

## 1. Méthodes et membres propres à `List<T>`

Cette catégorie regroupe les constructeurs, propriétés et méthodes définis directement sur `List<T>` (incluant celles mentionnées : `Add`, `Remove`, `Find`, `FindAll`, `BinarySearch`, `ConvertAll`, ainsi que les méthodes de tri, d'insertion et de recherche).

### Constructeurs et propriétés

|**Membre**|**Signature / Type**|**Rôle**|
|---|---|---|
|`List<T>()`|Constructeur|Crée une liste vide avec une capacité initiale de `0` (allouée au premier ajout).|
|`List<T>(int capacity)`|Constructeur|Crée une liste vide avec une capacité initiale réservée (`capacity`).|
|`List<T>(IEnumerable<T>)`|Constructeur|Crée une liste initialisée avec les éléments d'une autre séquence.|
|`Count`|`int` (propriété)|Nombre d'éléments actuellement présents dans la liste.|
|`Capacity`|`int` (propriété)|Taille du tableau interne avant prochaine réallocation (`Capacity >= Count`).|

### Méthodes propres à `List<T>`

|**Méthode**|**Retour**|**Rôle et comportement**|
|---|---|---|
|`Add(T item)`|`void`|Ajoute un élément à la fin de la liste.|
|`AddRange(IEnumerable<T>)`|`void`|Ajoute tous les éléments d'une collection à la fin de la liste.|
|`Insert(int index, T item)`|`void`|Insère un élément à l'index spécifié et décale les éléments suivants.|
|`Remove(T item)`|`bool`|Supprime la première occurrence de `item` (selon `EqualityComparer<T>.Default`). Renvoie `false` si absent.|
|`RemoveAt(int index)`|`void`|Supprime l'élément situé à `index`.|
|`RemoveAll(Predicate<T>)`|`int`|Supprime tous les éléments vérifiant le prédicat et renvoie le nombre d'éléments supprimés.|
|`Clear()`|`void`|Supprime tous les éléments (`Count` passe à `0` ; `Capacity` reste inchangée).|
|`Contains(T item)`|`bool`|Indique si `item` est présent dans la liste.|
|`IndexOf(T item)`|`int`|Renvoie l'index de la première occurrence de `item`, ou `-1` s'il n'est pas trouvé.|
|`IndexOf(T item, int index)`|`int`|Recherche à partir de l'index `index` inclus.|
|`Exists(Predicate<T>)`|`bool`|Renvoie `true` si au moins un élément satisfait le prédicat.|
|`Find(Predicate<T>)`|`T?`|Renvoie le premier élément satisfaisant le prédicat, ou `default` (`null` pour un type référence).|
|`FindIndex(Predicate<T>)`|`int`|Renvoie l'index du premier élément satisfaisant le prédicat, ou `-1`.|
|`FindAll(Predicate<T>)`|`List<T>`|Renvoie une **nouvelle `List<T>`** contenant tous les éléments vérifiant le prédicat.|
|`BinarySearch(T item)`|`int`|Recherche dichotomique (`O(log n)`). **Prérequis :** la liste doit déjà être triée selon l'ordre attendu ; renvoie un index négatif (complément à deux) si absent.|
|`ConvertAll<TOutput>(Converter<T, TOutput>)`|`List<TOutput>`|Convertit chaque élément vers `TOutput` et renvoie une **nouvelle `List<TOutput>`**.|
|`Sort()`|`void`|Trie la liste en place selon `IComparable<T>` ou `Comparer<T>.Default`.|
|`Sort(Comparison<T>)`|`void`|Trie la liste en place à l'aide d'un délégué de comparaison `(a, b) => ...`.|
|`Reverse()`|`void`|Inverse l'ordre des éléments en place.|
|`AsReadOnly()`|`ReadOnlyCollection<T>`|Renvoie un wrapper en lecture seule reflétant les modifications de la liste d'origine.|

### Focus sur les prédicats (`Predicate<T>`)

Un `Predicate<T>` est un délégué prenant un `T` et retournant un `bool`. Trois syntaxes sont possibles :



```C#
// 1. Expression lambda
lesEtudiants.RemoveAll(e => e.Option == "SISR");

// 2. Méthode anonyme
lesEtudiants.RemoveAll(delegate (Etudiant e) { return e.Option == "SISR"; });

// 3. Groupe de méthodes / pointeur de méthode
lesEtudiants.RemoveAll(EstEtudiantSisr);

private static bool EstEtudiantSisr(Etudiant e) => e.Option == "SISR";
```

## 2. Méthodes d'extension LINQ

Les méthodes d'extension LINQ (`System.Linq.Enumerable`) s'appliquent à toute séquence `IEnumerable<T>`, dont `List<T>`. Elles utilisent l'**exécution différée** (la requête ne s'exécute qu'à l'énumération via `foreach`, `.ToList()`, `.ToArray()`, `.Count()`, etc.) et ne modifient pas la `List<T>` d'origine.

### Méthodes LINQ fréquentes

| **Méthode LINQ**     | **Signature simplifiée**                    | **Rôle**                                                                                           |
| -------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Where`              | `Where(Func<T, bool>)`                      | Filtre les éléments selon une condition booléenne.                                                 |
| `Select`             | `Select(Func<T, TResult>)`                  | Projette (transforme) chaque élément en une nouvelle forme ou type.                                |
| `SelectMany`         | `SelectMany(Func<T, IEnumerable<TResult>>)` | Aplatit une séquence de séquences en une seule séquence plate.                                     |
| `Any`                | `Any(Func<T, bool>?)`                       | Renvoie `true` si la séquence (ou le filtre) contient au moins un élément.                         |
| `All`                | `All(Func<T, bool>)`                        | Renvoie `true` si **tous** les éléments vérifient la condition.                                    |
| `Distinct`           | `Distinct()` / `DistinctBy(...)`            | Élimine les doublons selon l'égalité par défaut ou une clé (`DistinctBy`).                         |
| `GroupBy`            | `GroupBy(Func<T, TKey>)`                    | Regroupe les éléments en séquences indexées par clé (`IGrouping<TKey, TElement>`).                 |
| `OrderBy` / `ThenBy` | `OrderBy(Func<T, TKey>)`                    | Trie en produisant une nouvelle séquence ordonnée (croissant par défaut ; variantes `Descending`). |
| `FirstOrDefault`     | `FirstOrDefault(Func<T, bool>?)`            | Renvoie le premier élément correspondant ou `default` si aucun élément ne convient.                |
### Exemples LINQ sur `List<Etudiant>`

```C#
// Filtrage -> matérialisation en List<T>
List<Etudiant> slam = lesEtudiants
    .Where(e => e.Option == "SLAM")
    .ToList();

// Projection (Select) et aplatissement (SelectMany)
IEnumerable<string> noms = lesEtudiants.Select(e => e.Nom);
IEnumerable<string> toutesLesCompetences = lesEtudiants.SelectMany(e => e.Competences);

// Prédicats globaux (Any / All)
bool aDesSisr = lesEtudiants.Any(e => e.Option == "SISR");
bool tousOntUnNom = lesEtudiants.All(e => !string.IsNullOrWhiteSpace(e.Nom));

// Dédoublonnage et regroupement
var optionsUniques = lesEtudiants.Select(e => e.Option).Distinct();
var parOption = lesEtudiants
    .GroupBy(e => e.Option)
    .Select(g => new { Option = g.Key, Effectif = g.Count() });
```

### Pour mieux comprendre la méthode SelectMany

`SelectMany` sert à **aplatir** une liste de listes (ou une liste d'objets contenant chacun une sous-liste) en **une seule liste plate**.

### L'analogie simple

Imagine plusieurs **sections** (SISR, SLAM), et chaque section contient une **liste d'étudiants** :

- **Avec `Select`** : tu obtiens une **liste de listes** (`List<List<Etudiant>>`) -> 2 paquets séparés.
    
- **Avec `SelectMany`** : tu ouvres tous les paquets et tu verses tout le monde dans **une seule grande liste** (`List<Etudiant>`).
    

### Exemple concret en C#

Soit la classe `Section` qui contient une liste d'étudiants :

```C#
public class Etudiant
{
    public string Nom { get; set; }
    public string Option { get; set; }

    public Etudiant(string nom, string option)
    {
        Nom = nom;
        Option = option;
    }
}

public class Section
{
    public string Code { get; set; }
    public List<Etudiant> Etudiants { get; set; } = new();
}
```

Soit une liste de sections

```C#
List<Section> lesSections = new()
{
    new Section
    {
        Code = "SIO1",
        Etudiants = new()
        {
            new Etudiant("BOULONGNE", "SISR"),
            new Etudiant("CREUZOT", "SLAM")
        }
    },
    new Section
    {
        Code = "SIO2",
        Etudiants = new()
        {
            new Etudiant("COLLINA", "SLAM"),
            new Etudiant("CUISINIER", "SISR")
        }
    }
};
```

En utilisant le méthode SelectMany sur l'objet lesSections, on peut récupérer l'ensemble des étudiants (fusion de toutes les sections)



```C#

List<Etudiant> tousLesEtudiants = lesSections
    .SelectMany(s => s.Etudiants)
    .ToList();
// Résultat : [ BOULONGNE, CREUZOT, COLLINA, CUISINIER ]
```

Sans `SelectMany`,il faudrait imbriquer deux boucles `foreach` :

```C#
List<Etudiant> tousLesEtudiants = new();
foreach (Section s in lesSections)
{
    foreach (Etudiant e in s.Etudiants)
    {
        tousLesEtudiants.Add(e);
    }
}
```

`SelectMany` possède une surcharge très pratique pour garder une info de la `Section` tout en parcourant chaque `Etudiant` :

```C#
var recap = lesSections.SelectMany(
    section => section.Etudiants,               
    (section, etudiant) => new                  
        {
        Classe = section.Code,
        Eleve = etudiant.Nom,
        Option = etudiant.Option
    }
).ToList();

// Résultat :
// { Classe = "SIO1", Eleve = "BOULONGNE", Option = "SISR" }
// { Classe = "SIO1", Eleve = "CREUZOT",   Option = "SLAM" }
// { Classe = "SIO2", Eleve = "COLLINA",   Option = "SLAM" }
// { Classe = "SIO2", Eleve = "CUISINIER", Option = "SISR" }
```

En résumé : **1 objet parent → N éléments enfants** = `SelectMany`.

## 3. Méthodes accessibles par l'intermédiaire d'interfaces

`List<T>` implémente plusieurs interfaces standards du .NET (`IList<T>`, `ICollection<T>`, `IEnumerable<T>`, `IReadOnlyList<T>`, `IReadOnlyCollection<T>`, ainsi que les versions non génériques `IList`, `ICollection`, `IEnumerable`).

Lorsqu'une variable ou un paramètre est typé via une interface, **seuls les membres définis par cette interface** (et ses interfaces parentes) sont directement exposés sans cast.

### Interfaces clés et membres exposés

|**Interface**|**Membres exposés (exemples)**|**Usage typique**|
|---|---|---|
|`IEnumerable<T>`|`GetEnumerator()`|Permet `foreach` et l'utilisation des méthodes d'extension LINQ.|
|`ICollection<T>`|`Count`, `IsReadOnly`, `Add(T)`, `Clear()`, `Contains(T)`, `CopyTo(T[], int)`, `Remove(T)`|Manipuler une collection mutable sans dépendre de l'indexation.|
|`IList<T>`|Hérite de `ICollection<T>` + `this[int index]`, `IndexOf(T)`, `Insert(int, T)`, `RemoveAt(int)`|Accès et modification positionnelle par index (`[]`, `Insert`, `RemoveAt`).|
|`IReadOnlyCollection<T>`|`Count`, `GetEnumerator()`|Exposer une taille et une énumération en lecture seule.|
|`IReadOnlyList<T>`|Hérite de `IReadOnlyCollection<T>` + `this[int index]`|Exposer un accès indexé en lecture seule (`liste[i]`, `Count`), sans `Add`/`Remove`/`Insert`.|

### Exemple d'accès via interfaces



```C#
List<Etudiant> listeConcrete = new();

// Via ICollection<T> : Add, Remove, Contains, Count disponibles ; pas d'indexeur []
ICollection<Etudiant> collection = listeConcrete;
collection.Add(new Etudiant("DUPONT", "Jean", "SLAM"));
bool supprime = collection.Remove(new Etudiant("DUPONT", "Jean", "SLAM"));

// Via IList<T> : indexation [], Insert, RemoveAt disponibles
IList<Etudiant> listeIndexee = listeConcrete;
listeIndexee.Insert(0, new Etudiant("MARTIN", "Léa", "SISR"));
Etudiant premier = listeIndexee[0];
listeIndexee.RemoveAt(0);

// Via IReadOnlyList<T> : lecture seule (ni Add, ni Remove, ni Clear)
IReadOnlyList<Etudiant> lectureSeule = listeConcrete;
int total = lectureSeule.Count;
Etudiant courant = lectureSeule[0];
```

## 4. Égalité des objets et tri

### Comparaison de contenu (`Equals`, `==`, `!=`, `GetHashCode`)

Par défaut, `==` sur des types référence compare les références mémoire. Pour comparer deux instances de `Etudiant` selon leur contenu (utilisé notamment par `Contains`, `IndexOf`, `Remove`, `Distinct`) :


```C#
public class Etudiant : IEquatable<Etudiant>
{
    public string Nom { get; set; } = string.Empty;
    public string Prenom { get; set; } = string.Empty;
    public string Option { get; set; } = string.Empty;

    public bool Equals(Etudiant? other)
    {
        if (other is null) return false;
        if (ReferenceEquals(this, other)) return true;

        return string.Equals(Nom, other.Nom, StringComparison.OrdinalIgnoreCase)
            && string.Equals(Prenom, other.Prenom, StringComparison.OrdinalIgnoreCase);
    }

    public override bool Equals(object? obj) => Equals(obj as Etudiant);

    public override int GetHashCode() =>
        HashCode.Combine(
            Nom.ToUpperInvariant(),
            Prenom.ToUpperInvariant()
        );

    public static bool operator ==(Etudiant? left, Etudiant? right) =>
        Equals(left, right);

    public static bool operator !=(Etudiant? left, Etudiant? right) =>
        !Equals(left, right);
}
```

### Tri interne (`IComparable<T>`) et tri externe


```C#
// Ordre naturel via IComparable<T> -> lesEtudiants.Sort()
public class EtudiantComparable : Etudiant, IComparable<EtudiantComparable>
{
    public int CompareTo(EtudiantComparable? other)
    {
        if (other is null) return 1;
        int res = string.Compare(Nom, other.Nom, StringComparison.OrdinalIgnoreCase);
        return res != 0 ? res : string.Compare(Prenom, other.Prenom, StringComparison.OrdinalIgnoreCase);
    }
}

// Tri sur place avec délégué Comparison<T>
lesEtudiants.Sort((a, b) => string.Compare(a.Option, b.Option, StringComparison.OrdinalIgnoreCase));

// Nouvelle séquence triée via LINQ
var tries = lesEtudiants
    .OrderBy(e => e.Nom)
    .ThenBy(e => e.Prenom)
    .ToList();
```

## 5. Encapsulation et initialisation

### Exposer une collection en lecture seule


```C#
public class Section
{
    private readonly List<Etudiant> _etudiants = new();

    public IReadOnlyList<Etudiant> Etudiants => _etudiants.AsReadOnly();

    public void AjouterEtudiant(Etudiant etudiant)
    {
        ArgumentNullException.ThrowIfNull(etudiant);
        _etudiants.Add(etudiant);
    }
}
```

### Syntaxes d'instanciation et comparaisons de chaînes


```C#
List<Etudiant> v1 = new List<Etudiant>();
var v2 = new List<Etudiant>();
List<Etudiant> v3 = new();
List<Etudiant> v4 = new(50);
List<Etudiant> v5 = [new Etudiant("DUPONT", "Jean", "SLAM")]; // Collection expression (C# 12+)

// Comparaison insensible à la casse et aux accents
bool memeNom = string.Compare(
    "Élodie",
    "elodie",
    System.Globalization.CultureInfo.CurrentCulture,
    System.Globalization.CompareOptions.IgnoreNonSpace | System.Globalization.CompareOptions.IgnoreCase
) == 0;
```

## 6. Récapitulatif : quand utiliser quoi ?

|**Besoin**|**Approche recommandée**|
|---|---|
|Ajouter, insérer, retirer ou vider des éléments sur place|Méthodes `List<T>` : `Add`, `Insert`, `Remove`, `RemoveAt`, `RemoveAll`, `Clear`|
|Rechercher rapidement dans une liste **déjà triée**|`List<T>.BinarySearch`|
|Transformer directement en une nouvelle `List<TOutput>`|`List<T>.ConvertAll` ou LINQ `.Select(...).ToList()`|
|Filtrer, projeter, regrouper, vérifier (`Any`/`All`) ou chaîner des requêtes|Méthodes LINQ (`Where`, `Select`, `SelectMany`, `GroupBy`, `Distinct`, `Any`, `All`)|
|Exposer ou passer une collection avec un contrat restreint|Interfaces (`IReadOnlyList<T>`, `ICollection<T>`, `IList<T>`, `IEnumerable<T>`)|