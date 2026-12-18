# 1. Présentation

La classe `SortedDictionary<TCle, TValeur>` implémente un dictionnaire trié associant une **clé** de type `TCle` à une **valeur** de type `TValeur`. Elle est définie dans l'espace de noms `System.Collections.Generic`.

- Toutes les clés doivent être **uniques** ; chaque clé référence exactement une valeur.
- Les couples (clé/valeur) sont **automatiquement triés selon la clé**, sans qu'aucune méthode `Sort()` ne soit nécessaire. Le tri s'appuie sur l'interface `IComparable<T>` de la clé : pour les types primitifs comme `string`, l'ordre alphabétique est utilisé par défaut.
- L'opérateur d'indexation `[]` donne accès à une valeur à partir de sa clé : `lesElements[cle]`.

> **À retenir** : `SortedDictionary` est implémentée par un arbre binaire de recherche équilibré. L'accès, l'insertion et la suppression par clé sont en **O(log n)**, contre O(1) pour un `Dictionary` non trié, mais l'ordre est garanti en permanence. Un dictionnaire est utile lorsque l'accès aux objets s'effectue par la clé, et permet de traduire une classe d'association d'un diagramme de classes. Si l'on doit filtrer, rechercher ou trier sur d'autres critères que la clé, une collection (`List<T>`) est généralement plus adaptée.

🔗 [Documentation officielle Microsoft](https://learn.microsoft.com/fr-fr/dotnet/api/system.collections.generic.sorteddictionary-2)

# 2. Les membres de la classe

## Constructeurs

| **Constructeur**                                    | **Rôle**                                                                                       |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `SortedDictionary<TCle, TValeur>()`                  | Instancie un nouveau dictionnaire trié vide.                                                    |
| `SortedDictionary<TCle, TValeur>(IComparer<TCle>)`   | Instancie un dictionnaire trié vide utilisant le comparateur de clés spécifié.                  |
| `SortedDictionary<TCle, TValeur>(IDictionary<TCle, TValeur>)` | Initialise un dictionnaire trié contenant les couples copiés du dictionnaire spécifié. |

> L'utilisation d'un comparateur est le moyen idiomatique de gérer la casse des clés : `new SortedDictionary<string, Rayon>(StringComparer.OrdinalIgnoreCase)`.

## Propriétés

| **Propriété** | **Type**                 | **Rôle**                                                                 |
| ------------- | ------------------------ | ------------------------------------------------------------------------ |
| `Count`       | `int`                    | Nombre de couples (clé/valeur) actuellement présents dans le dictionnaire. |
| `Keys`        | `ICollection<TCle>`      | Collection des clés du dictionnaire, triée selon les clés.                |
| `Values`      | `ICollection<TValeur>`   | Collection des valeurs du dictionnaire, triée selon les clés.             |
| `[]` (Item)   | `TValeur`                | Indexeur : lecture par clé ; l'affectation ajoute ou remplace la valeur.  |

`Keys` et `Values` possèdent chacune une propriété `Count`.

> ⚠️ L'indexeur `lesElements[cle]` **lève une `KeyNotFoundException`** si la clé n'existe pas. Pour une lecture sûre, préférer `TryGetValue` ou `GetValueOrDefault`.

## Principales méthodes

| **Méthode**                              | **Type de retour** | **Rôle**                                                                                          |
| ----------------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `Add(TCle cle, TValeur valeur)`           | `void`             | Ajoute le couple (clé/valeur). **Exception** si la clé existe déjà.                                 |
| `Clear()`                                 | `void`             | Vide le dictionnaire de tous ses couples.                                                           |
| `ContainsKey(TCle cle)`                   | `bool`             | Renvoie `true` si la clé est présente.                                                              |
| `ContainsValue(TValeur valeur)`           | `bool`             | Renvoie `true` si une valeur (comparée par `Equals`) est présente. Parcours complet : O(n).         |
| `Remove(TCle cle)`                        | `bool`             | Supprime le couple associé à la clé. Retourne `false` (sans exception) si la clé est inexistante.    |
| `TryGetValue(TCle cle, out TValeur valeur)` | `bool`           | Renvoie `true` si la clé existe et alimente `valeur` avec la valeur associée (sinon `default`).      |
| `GetValueOrDefault(TCle cle)` (extension) | `TValeur?`         | Retourne la valeur associée à la clé, ou `default` (compatible réf. nullable : `null`) sans exception. |

## Focus sur l'accès par clé

```csharp
// 1. Indexeur : exception si la clé n'existe pas (à réserver aux clés garanties présentes)
Article a = lesArticles[reference];

// 2. TryGetValue : un seul parcours, test d'existence intégré (recommandé)
if (lesArticles.TryGetValue(reference, out Article? a)) {
    Console.WriteLine(a.Designation);
}

// 3. GetValueOrDefault : concis, un null signifie "absent"
Article? a = lesArticles.GetValueOrDefault(reference);
```

# 3. Parcours du dictionnaire

Il n'est **pas possible d'ajouter, de supprimer ou de modifier un élément** du dictionnaire en le parcourant avec `foreach` (exception `InvalidOperationException`). Pour ce faire, parcourir une copie obtenue par `ToList()`.

```csharp
// Balayage par les clés
foreach (string cle in d.Keys) {
    Console.WriteLine(d[cle]);
}

// Balayage par les valeurs
foreach (Etudiant e in d.Values) {
    Console.WriteLine(e);
}

// Balayage par le couple clé/valeur (comportement par défaut du foreach sur un dictionnaire)
foreach (KeyValuePair<string, Etudiant> unCouple in d) {
    Console.WriteLine($"{unCouple.Key} {unCouple.Value}");
}

// Parcours d'une copie pour pouvoir modifier en cours de boucle
foreach (string cle in d.Keys.ToList()) {
    d[cle] = …;
}
```

# 4. Exemples d'utilisation

## 4.1. Déclaration et instanciation

```csharp
// Dictionnaire vide : le nom de l'étudiant sert de clé d'accès
SortedDictionary<string, Etudiant> lesEtudiants = new SortedDictionary<string, Etudiant>();

// Avec initialisation des valeurs
SortedDictionary<string, Etudiant> lesEtudiantsAvecValeurs = new SortedDictionary<string, Etudiant>() {
    { "Agoyer",   new Etudiant("AGOYER",    "Aristide", "SLAM") },
    { "Lacorne",  new Etudiant("LACORNE",   "Clement",  "SISR") },
    { "Goussard", new Etudiant("GOUSSARD",  "Vincent",  "SISR") }
};
```

## Notations modernes

```csharp
var dico = new SortedDictionary<string, Etudiant>();          // Typage implicite (var)
SortedDictionary<string, Etudiant> dico = new();              // Target-typed new (C# 9+)
SortedDictionary<string, Etudiant> dico = new(StringComparer.OrdinalIgnoreCase); // Clés insensibles à la casse
```

## 4.2. Ajout et modification

```csharp
// Via une variable
Etudiant x = new Etudiant("COLLINA", "Mathéo", "SLAM");
lesEtudiants.Add("Collina", x);

// Directement
lesEtudiants.Add("Cuisinier", new Etudiant("CUISINIER", "Hugo", "SISR"));
```

- `Add(cle, valeur)` : **exception** si la clé existe déjà.
- `lesEtudiants[cle] = valeur` : ajoute la clé si elle n'existe pas, sinon **remplace** l'ancienne valeur (qui est perdue).

## 4.3. Suppression

```csharp
// Aucune exception si la clé n'existe pas : la méthode retourne simplement false
bool supprime = lesEtudiants.Remove("Poulet");
```

## 4.4. Recherche

```csharp
// Par la méthode ContainsKey
if (lesEtudiants.ContainsKey(cle)) {
    Console.WriteLine(lesEtudiants[cle]);
}

// Par la méthode TryGetValue (recommandée : un seul parcours)
if (lesEtudiants.TryGetValue(cle, out Etudiant? e)) {
    Console.WriteLine(e);
}

// Par la méthode ContainsValue (parcours complet, O(n))
if (lesEtudiants.ContainsValue(e)) {
    Console.WriteLine("L'étudiant est présent");
}

// Recherche LINQ sur les valeurs
Etudiant? x = lesEtudiants.Values.FirstOrDefault(l =>
    l.Nom.Equals(nom, StringComparison.OrdinalIgnoreCase) &&
    l.Prenom.Equals(prenom, StringComparison.OrdinalIgnoreCase)
);
```

## 4.5. Filtrage d'une sous-collection

```csharp
// Filtre LINQ sur les valeurs (les clés restent exclues du critère)
List<Etudiant> lesSLAM = lesEtudiants.Values.Where(x => x.Option == "SLAM").ToList();

// Ou sur les couples si la clé intervient dans le critère
var resultat = lesEtudiants.Where(c => c.Value.Nom.IndexOf(valeur, StringComparison.OrdinalIgnoreCase) >= 0)
                           .Select(c => c.Value)
                           .ToList();
```

> ⚠️ `Values` est une `ICollection<TValeur>` : pour enchaîner des méthodes spécifiques à `List` comme `FindAll`, il faut d'abord en faire une liste copie : `new List<Etudiant>(lesEtudiants.Values)`.

# 5. Tri des éléments

Les couples sont **toujours triés selon la clé** par le dictionnaire lui-même : il n'existe aucune méthode `Sort()`. L'ordre de tri de la clé est défini par :

- l'interface `IComparable<T>` (ou `IComparable`) implémentée par le type de la clé, ou
- le comparateur `IComparer<TCle>` passé au constructeur.

```csharp
// Clés triées naturellement : 2023, 2024, 2025...
SortedDictionary<int, Etudiant> d = new();

// Clés triées sans sensibilité à la casse
SortedDictionary<string, Rayon> lesRayons = new(StringComparer.OrdinalIgnoreCase);
```

Pour afficher les éléments dans un ordre **différent de l'ordre des clés**, utiliser LINQ `OrderBy` :

```csharp
// Tri des couples sur la valeur
foreach (KeyValuePair<string, Etudiant> unCouple in lesEtudiants.OrderBy(c => c.Value)) {
    Console.WriteLine(unCouple.Value);
}
```

> Si un tri sur la valeur est systématique, le choix d'un dictionnaire n'est sans doute pas la bonne structure : une collection (par exemple `List<T>` avec `Sort()`, ou un `SortedSet<T>` avec un `IComparer<T>` sur l'objet complet) est plus appropriée.

# 6. Encapsulation & Itérateurs

## Exposition en lecture seule (Recommandée)

Un dictionnaire n'a pas de méthode `AsReadOnly()` comme `List` : l'exposition sécurisée passe par l'**interface** `IReadOnlyDictionary<TCle, TValeur>`, qui n'expose ni `Add`, ni `Remove`, ni l'indexeur en écriture.

```csharp
public class Section {
    private readonly SortedDictionary<string, Etudiant> lesEtudiants = new();

    // Interface de lecture seule : pas de .Add()/.Remove() possible de l'extérieur
    public IReadOnlyDictionary<string, Etudiant> LesEtudiants => lesEtudiants;

    public void AjouterEtudiant(Etudiant e) => lesEtudiants.Add(e.Nom, e);
}
```

> **Alternative** : si le code appelant ne doit voir que les objets (comme une collection), exposer uniquement les valeurs tout en gardant le dictionnaire interne :
>
> ```csharp
> private readonly SortedDictionary<string, Etudiant> lesEtudiants = new();
>
> // Le programme appelant garde un foreach (Etudiant e in section.LesEtudiants) inchangé
> public IReadOnlyList<Etudiant> LesEtudiants => lesEtudiants.Values.ToList().AsReadOnly();
> ```

## Rendre une classe énumérable (`IEnumerable<T>`)

Ici, le foreach sur la classe parcourt les couples (clé/valeur), comme un dictionnaire :

```csharp
public class Panier : IEnumerable<KeyValuePair<Article, int>> {
    private readonly Dictionary<Article, int> contenu = new();

    public IEnumerator<KeyValuePair<Article, int>> GetEnumerator()
        => contenu.GetEnumerator();

    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

// Utilisation :
foreach (var couple in p) {
    Console.WriteLine($"{couple.Key} : {couple.Value}");
}
```

# 7. Principales méthodes d'extension LINQ

| **Catégorie**    | **Méthodes / Exemple**                   | **Description**                       |
| ---------------- | ---------------------------------------- | ------------------------------------- |
| **Tri**          | `OrderBy(c => c.Key)`, `ThenBy()`, `OrderByDescending()` | Crée une nouvelle séquence triée.     |
| **Filtrage**     | `Where(c => c.Value.Promotion == 2026)`   | Filtre selon un critère.              |
| **Extraction**   | `Select(c => c.Value)`                    | Projette les couples vers leurs valeurs ou clés. |
| **Agrégation**   | `Min()`, `Max()`, `Average()`, `Sum()`, `Count()` | Calculs statistiques sur les données. |
| **Regroupement** | `GroupBy()` + `Select()`                  | Équivalent d'un `GROUP BY` SQL.       |

> Les méthodes LINQ sur un dictionnaire itèrent sur des `KeyValuePair<TCle, TValeur>` : prendre `c.Value` pour travailler sur les objets, `c.Key` pour les clés. `lesEtudiants.Values.ToDictionary(e => e.Nom)` permet aussi de reconstruire un dictionnaire sous d'autres clés.