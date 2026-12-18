# 1. Présentation

La classe `Dictionary<TCle, TValeur>` implémente un dictionnaire associant une **clé** de type `TCle` à une **valeur** de type `TValeur`, **sans ordre garanti**. Elle est définie dans l'espace de noms `System.Collections.Generic`.

- Toutes les clés doivent être **uniques** ; chaque clé référence exactement une valeur.
- L'ordre de parcours n'est **pas garanti** : ni l'ordre d'insertion, ni l'ordre des clés. Si un affichage trié est nécessaire, il faut trier explicitement (`OrderBy`) à chaque parcours.
- L'opérateur d'indexation `[]` donne accès à une valeur à partir de sa clé : `lesElements[cle]`.

> **À retenir** : `Dictionary` est implémentée par une **table de hachage** : une fonction de hachage calcule directement, depuis la clé, l'emplacement de la valeur dans un tableau. L'accès, l'ajout et la suppression par clé sont donc en **O(1) en moyenne**, indépendants du nombre d'éléments : c'est la structure d'accès par clé la plus rapide du framework. Elle ne garantit en revanche aucun ordre : dès que le parcours doit se faire dans l'ordre des clés, utiliser un `SortedDictionary<K, V>` (O(log n), tri permanent).

🔗 [Documentation officielle Microsoft](https://learn.microsoft.com/fr-fr/dotnet/api/system.collections.generic.dictionary-2)

# 2. Les membres de la classe

## Constructeurs

| **Constructeur**                                  | **Rôle**                                                                        |
| ------------------------------------------------- | -------------------------------------------------------------------------------- |
| `Dictionary<TCle, TValeur>()`                      | Instancie un nouveau dictionnaire vide.                                          |
| `Dictionary<TCle, TValeur>(int capacity)`          | Instancie un dictionnaire vide avec la capacité initiale spécifiée.              |
| `Dictionary<TCle, TValeur>(IEqualityComparer<TCle>)` | Instancie un dictionnaire vide utilisant le comparateur de clés spécifié.      |
| `Dictionary<TCle, TValeur>(IDictionary<TCle, TValeur>)` | Initialise un dictionnaire contenant les couples copiés du dictionnaire spécifié. |

> L'utilisation d'un comparateur est le moyen idiomatique de gérer la casse des clés : `new Dictionary<string, Rayon>(StringComparer.OrdinalIgnoreCase)`.

## Propriétés

| **Propriété** | **Type**               | **Rôle**                                                                  |
| ------------- | ---------------------- | ------------------------------------------------------------------------- |
| `Count`       | `int`                  | Nombre de couples (clé/valeur) actuellement présents dans le dictionnaire. |
| `Keys`        | `KeyCollection / ICollection<TCle>`    | Collection des clés du dictionnaire (**sans ordre garanti**).              |
| `Values`      | `ValueCollection / ICollection<TValeur>` | Collection des valeurs du dictionnaire (**sans ordre garanti**).        |
| `[]` (Item)   | `TValeur`              | Indexeur : lecture par clé ; l'affectation ajoute ou remplace la valeur.   |

`Keys` et `Values` possèdent chacune une propriété `Count`.

> ⚠️ L'indexeur `lesElements[cle]` **lève une `KeyNotFoundException`** si la clé n'existe pas. Pour une lecture sûre, préférer `TryGetValue` ou `GetValueOrDefault`.

## Principales méthodes

| **Méthode**                                | **Type de retour** | **Rôle**                                                                                          |
| ------------------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `Add(TCle cle, TValeur valeur)`             | `void`             | Ajoute le couple (clé/valeur). **Exception** si la clé existe déjà.                                 |
| `Clear()`                                   | `void`             | Vide le dictionnaire de tous ses couples.                                                           |
| `ContainsKey(TCle cle)`                     | `bool`             | Renvoie `true` si la clé est présente. O(1) en moyenne.                                             |
| `ContainsValue(TValeur valeur)`             | `bool`             | Renvoie `true` si une valeur (comparée par `Equals`) est présente. Parcours complet : O(n).         |
| `Remove(TCle cle)`                          | `bool`             | Supprime le couple associé à la clé. Retourne `false` (sans exception) si la clé est inexistante.    |
| `TryGetValue(TCle cle, out TValeur valeur)` | `bool`             | Renvoie `true` si la clé existe et alimente `valeur` avec la valeur associée (sinon `default`).      |
| `EnsureCapacity(int capacite)`              | `int`              | Pré-alloue la capacité nécessaire (évite des réallocations sur de gros volumes).                    |
| `GetValueOrDefault(TCle cle)` (extension)   | `TValeur?`         | Retourne la valeur associée à la clé, ou `default` (compatible réf. nullable : `null`) sans exception. |

## Focus sur l'accès par clé

```csharp
// 1. Indexeur : exception si la clé n'existe pas (à réserver aux clés garanties présentes)
Article a = lesArticles[reference];

// 2. TryGetValue : un seul parcours (ici : un seul hachage), test d'existence intégré (recommandé)
if (lesArticles.TryGetValue(reference, out Article? a)) {
    Console.WriteLine(a.Designation);
}

// 3. GetValueOrDefault : concis, un null signifie "absent"
Article? a = lesArticles.GetValueOrDefault(reference);
```

# 3. Parcours du dictionnaire

Il n'est **pas possible d'ajouter, de supprimer ou de modifier un élément** du dictionnaire en le parcourant avec `foreach` (exception `InvalidOperationException`). Pour ce faire, parcourir une copie obtenue par `ToList()`.

> ⚠️ Contrairement au `SortedDictionary`, l'**ordre de parcours n'est pas défini** : toute logique dépendant d'un ordre (affichage trié, plage de clés) doit trier explicitement.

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
// Dictionnaire vide : la référence de l'article sert de clé d'accès
Dictionary<int, Article> lesArticles = new Dictionary<int, Article>();

// Avec initialisation des valeurs
Dictionary<int, Article> lesArticlesAvecValeurs = new Dictionary<int, Article>() {
    { 100, new Article(100, "Clavier mécanique", 79.9m, "INFO") },
    { 205, new Article(205, "Écran 24 pouces",   149.0m, "INFO") }
};
```

## Notations modernes

```csharp
var dico = new Dictionary<int, Etudiant>();          // Typage implicite (var)
Dictionary<string, Etudiant> dico = new();           // Target-typed new (C# 9+)
Dictionary<string, Etudiant> dico = new(StringComparer.OrdinalIgnoreCase); // Clés insensibles à la casse
Dictionary<string, Etudiant> dico = new(1000);       // Capacité initiale (gros volumes connus)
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
- `lesEtudiants[cle] = valeur` : ajoute la clé si elle n'existe pas, sinon **remplace** l'ancienne valeur (qui est perdue). C'est la façon idiomatique de faire un "upsert".

## 4.3. Suppression

```csharp
// Aucune exception si la clé n'existe pas : la méthode retourne simplement false
bool supprime = lesEtudiants.Remove("Poulet");
```

## 4.4. Recherche

```csharp
// Par la méthode ContainsKey (O(1) en moyenne)
if (lesEtudiants.ContainsKey(cle)) {
    Console.WriteLine(lesEtudiants[cle]);
}

// Par la méthode TryGetValue (recommandée : un seul hachage)
if (lesEtudiants.TryGetValue(cle, out Etudiant? e)) {
    Console.WriteLine(e);
}

// Par la méthode ContainsValue (parcours complet, O(n) : à éviter sur de gros volumes)
if (lesEtudiants.ContainsValue(e)) {
    Console.WriteLine("L'étudiant est présent");
}

// Recherche LINQ sur les valeurs
Etudiant? x = lesEtudiants.Values.FirstOrDefault(l =>
    l.Nom.Equals(nom, StringComparison.OrdinalIgnoreCase) &&
    l.Prenom.Equals(prenom, StringComparison.OrdinalIgnoreCase)
);
```

## 4.5. Filtrage et tri (le point faible du Dictionary)

```csharp
// Filtre LINQ sur les valeurs : possible, mais aucun ordre de résultat garanti
List<Etudiant> lesSLAM = lesEtudiants.Values.Where(x => x.Option == "SLAM").ToList();

// Pour un affichage trié, tri explicite à CHAQUE parcours : O(n log n) à chaque fois
foreach (Etudiant e in lesEtudiants.Values.OrderBy(e => e.Nom)) {
    Console.WriteLine(e);
}

// Tri des couples sur les clés, à chaque fois aussi
foreach (KeyValuePair<string, Etudiant> c in lesEtudiants.OrderBy(c => c.Key)) {
    Console.WriteLine(c.Value);
}
```

> Si ce tri est systématique, c'est le signe que `SortedDictionary<K, V>` (tri permanent) est la bonne structure : voir section 8.

# 5. Tri des éléments

Le `Dictionary` **ne trie rien** : aucune méthode `Sort()`, aucun ordre interne garanti. Les solutions sont :

- trier explicitement avec LINQ à chaque parcours (`OrderBy`, O(n log n) à chaque fois),
- utiliser un `SortedDictionary<K, V>` si l'ordre par clé est une exigence permanente,
- trier une copie : `new List<Valeur>(dico.Values)` puis `Sort()` sur la liste copie.

# 6. Encapsulation & Itérateurs

## Exposition en lecture seule (Recommandée)

Un dictionnaire n'a pas de méthode `AsReadOnly()` comme `List` : l'exposition sécurisée passe par l'**interface** `IReadOnlyDictionary<TCle, TValeur>`, qui n'expose ni `Add`, ni `Remove`, ni l'indexeur en écriture.

```csharp
public class Section {
    private readonly Dictionary<string, Etudiant> lesEtudiants = new();

    // Interface de lecture seule : pas de .Add()/.Remove() possible de l'extérieur
    public IReadOnlyDictionary<string, Etudiant> LesEtudiants => lesEtudiants;

    public void AjouterEtudiant(Etudiant e) => lesEtudiants.Add(e.Nom, e);
}
```

> **Alternative** : si le code appelant ne doit voir que les objets (comme une collection), exposer uniquement les valeurs tout en gardant le dictionnaire interne :
>
> ```csharp
> private readonly Dictionary<string, Etudiant> lesEtudiants = new();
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
| **Tri**          | `OrderBy(c => c.Key)`, `ThenBy()`, `OrderByDescending()` | Crée une nouvelle séquence triée (nécessaire, car aucun ordre garanti). |
| **Filtrage**     | `Where(c => c.Value.Promotion == 2026)`   | Filtre selon un critère.              |
| **Extraction**   | `Select(c => c.Value)`                    | Projette les couples vers leurs valeurs ou clés. |
| **Agrégation**   | `Min()`, `Max()`, `Average()`, `Sum()`, `Count()` | Calculs statistiques sur les données. |
| **Regroupement** | `GroupBy()` + `ToDictionary()`            | `GroupBy` équivaut à un `GROUP BY` SQL ; `ToDictionary(e => e.Code)` construit un dictionnaire indexé pour des accès O(1) ensuite. |

> Les méthodes LINQ sur un dictionnaire itèrent sur des `KeyValuePair<TCle, TValeur>` : prendre `c.Value` pour travailler sur les objets, `c.Key` pour les clés.

# 8. Dictionary ou SortedDictionary : comment choisir ?

Les deux structures exposent la **même interface** de base : le choix dépend uniquement de **la façon dont on accède aux données**.

## Complexité des principales opérations

| **Opération**          | `Dictionary<K, V>` | `SortedDictionary<K, V>`       |
| ---------------------- | ------------------ | ------------------------------ |
| Recherche par clé      | **O(1)** en moyenne | O(log n)                       |
| Ajout                  | **O(1)** amorti    | O(log n) + rééquilibrage       |
| Suppression par clé    | **O(1)** en moyenne | O(log n) + rééquilibrage      |
| Recherche par valeur   | O(n)               | O(n)                           |
| Parcours trié par clé  | ❌ à trier à chaque fois : O(n log n) | ✅ **gratuit et permanent** |
| Recherche par plage de clés ("entre A et B") | ❌ parcours complet | ✅ efficace, native |
| Mémoire / localité cache | ✅ tableaux contigus, très rapide en pratique | arbre dispersé, plus de sauts mémoire |

## ✅ Utiliser `Dictionary<K, V>` quand…

- l'accès se fait **uniquement par la clé** (identifiant, référence, code) et **l'ordre d'affichage n'a pas d'importance** ;
- les données alimentent une **traduction / correspondance** (nom → objet, code → libellé) ou un **index** temporaire (compter des occurrences, éviter un O(n²)) ;
- la performance de l'accès est critique sur de gros volumes ;
- un tri ponctuel peut se faire au coup par coup avec LINQ.

```csharp
// Index par référence : aucun affichage trié attendu
Dictionary<int, Article> index = lesArticles.ToDictionary(a => a.Reference);
Article? a = index.GetValueOrDefault(1234);          // O(1)

// Compteur d'occurrences (upsert via l'indexeur)
Dictionary<string, int> compteurs = new();
foreach (var v in lesVentes)
    compteurs[v.Rayon] = compteurs.GetValueOrDefault(v.Rayon) + 1;
```

## ✅ Utiliser `SortedDictionary<K, V>` quand…

- les éléments doivent être **toujours parcourus dans l'ordre des clés** (listes de rayons par code, catalogues par référence) ;
- on veut **supprimer tout tri manuel** : plus de `Sort()` après chaque ajout ni d'`OrderBy` à chaque affichage ;
- on a besoin de **recherches par plage** de clés (toutes les clés entre deux bornes, première clé ≥ X).

```csharp
// Rayons toujours affichés par code, TryGetValue efficace, zéro tri manuel
SortedDictionary<string, Rayon> lesRayons = new(StringComparer.OrdinalIgnoreCase);
foreach (Rayon r in lesRayons.Values) { ... }        // ordre garanti
if (lesRayons.TryGetValue("AB", out Rayon? r)) { ... }  // O(log n)
```

## 🧭 Règle de décision en une ligne

> **Accès par clé, ordre sans importance → `Dictionary`. Ordre des clés exigé en permanence → `SortedDictionary`. Le tri sur un autre critère que la clé est systématique → ni l'un ni l'autre : une collection (`List<T>`) triée avec `Sort()` est plus adaptée.**

Le surcoût du `SortedDictionary` (O(1) → O(log n)) est invisible à l'échelle d'une application de gestion : ~20 comparaisons par accès pour un million d'entrées. Le bon critère n'est donc **pas la performance, mais le besoin d'ordre**.