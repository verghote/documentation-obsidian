# 1. Présentation

La **complexité** mesure combien d'operations effectue un algorithme (ou une structure de données) lorsque la taille des données `n` grandit. On l'exprime en notation **Big O**, qui décrit la **tendance** du coût quand `n` devient grand, en ignorant les constantes.

> **À retenir** : la question posée par Big O n'est pas « combien de microsecondes ? » mais « si mes données multiplient leur taille par 10, mon temps de traitement explose-t-il ou reste-t-il raisonnable ? ». C'est un ordre de grandeur asymptotique : `O(n)` reste `O(n)` même si l'on fait 3 fois moins d'opérations.

Deux notions complémentaires :

- **Complexité temporelle** : nombre d'opérations en fonction de `n` (le sujet de ce document).
- **Complexité spatiale** : mémoire occupée en fonction de `n`.

🔗 [Analyse de la complexité des algorithmes (Wikipédia)](https://fr.wikipedia.org/wiki/Analyse_de_la_complexit%C3%A9_des_algorithmes) · [Big O Notation (freeCodeCamp)](https://www.freecodecamp.org/news/big-o-notation-explained/)

# 2. Les grandes classes de complexité

Des plus rapides aux plus lentes quand `n` grandit :

| **Notation** | **Nom**             | **Tendance**                                  | **Exemple concret**                                        |
| ------------ | ------------------- | --------------------------------------------- | ---------------------------------------------------------- |
| O(1)         | Constante           | Temps **indépendant** de `n`                  | Accéder à `tableau[i]` ; poser un livre sur une pile        |
| O(log n)     | Logarithmique       | Doubler `n` n'ajoute qu'**un cran d'effort**  | Recherche dichotomique ; rechercher dans un annuaire papier |
| O(n)         | Linéaire            | Le coût **grandit proportionnellement** à `n` | Parcourir toute une `List` avec `foreach`                   |
| O(n log n)   | Quasi-linéaire      | Croissance soutenue mais maîtrisée            | Tri efficace (`List.Sort()`, heapsort, autres `O(n log n)`) |
| O(n²)        | Quadratique         | Doubler `n` **quadruple** le coût             | Boucles imbriquées ; tri « naïf » par comparaison de toutes paires |
| O(2ⁿ)        | Exponentielle       | Coût **explosif**, quasi inutilisable à froid | Énumérer tous les sous-ensembles d'un ensemble de `n` objets |

## Pour sentir la différence : nombre d'opérations pour n = 1 000 000

| **Complexité** | **Opérations approximatives** | **Lecture**                       |
| -------------- | ----------------------------- | --------------------------------- |
| O(1)           | 1                             | immédiat                          |
| O(log n)       | ≈ 20                          | immédiat                          |
| O(n)           | 1 000 000                     | occasion sans problème            |
| O(n log n)     | ≈ 20 000 000                  | encore acceptable                 |
| O(n²)          | 1 000 000 000 000 (10¹²)      | minutes à heures : à éviter       |

> Retenir la règle du **logarithme de base 2** : `log₂(1 000 000) ≈ 20`. Une structure en `O(log n)` (comme les arbres équilibrés) divise l'espace de recherche par 2 à chaque étape : sur un million d'éléments, il ne reste qu'une vingtaine d'étapes à faire.

# 3. O(1) : accès constant

Le coût ne dépend **pas** du nombre d'éléments. Peu importe que la structure contienne 10 ou 10 millions d'éléments, l'opération prend le même temps.

En C#, typiquement :

```csharp
int[] tableau = new int[1_000_000];
int x = tableau[500_000];             // O(1) : calcul direct de l'adresse mémoire

List<Article> lesArticles = new();
lesArticles.Add(a);                    // O(1) amorti (avec de rares réallocations)
lesArticles[0]                         // O(1) : accès direct à l'index

Dictionary<int, Article> dico = new();
dico.TryGetValue(reference, out a);    // O(1) en moyenne : adressage par fonction de hachage
```

> **Limites** : O(1) ne garantit pas toujours le pire cas. Un `Dictionary` en moyenne O(1) peut dégrader en O(n) si toutes les clés produisent la même valeur de hachage (collision totale). C'est pourquoi la documentation parle de O(1) « amorti » ou « en moyenne ».

# 4. O(log n) : accès logarithmique

À chaque étape, on **élimine la moitié** des candidats restants. Le nombre d'étapes est donc le nombre de fois que l'on peut diviser `n` par 2, soit `log₂(n)`.

## L'annuaire papier : l'intuition

Chercher « Martin » dans un annuaire de 1 000 pages :

- **Recherche linéaire** (O(n)) : feuiller page par page → jusqu'à 1 000 vérifications.
- **Recherche dichotomique** (O(log n)) : ouvrir au milieu, comparer, écarter la moitié inutile, recommencer → seulement ≈ 10 étapes, quel que soit le nom cherché.

## En C# : le `SortedDictionary` (arbre binaire de recherche équilibré)

Un `SortedDictionary` stocke ses couples dans un **arbre binaire de recherche équilibré**. À chaque nœud, une comparaison avec la clé recherchée permet de descendre à gauche ou à droite, éliminant la moitié des clés possibles :

```csharp
SortedDictionary<string, Rayon> lesRayons = new(StringComparer.OrdinalIgnoreCase);

lesRayons.TryGetValue("ABC", out r);     // O(log n)
lesRayons.ContainsKey("ABC");             // O(log n)
lesRayons.Add("ABC", r);                  // O(log n)
lesRayons.Remove("ABC");                  // O(log n)
```

> **Trade-off fondamental** : un arbre est plus lent à parcourir qu'un tableau (complexité mémoire, localité du cache) et l'insertion coûte `O(log n)` (contre O(1) amorti pour un `List.Add` en fin de liste). Mais il fournit en contrepartie :
> - un **ordre garanti** sur les clés en permanence (pas besoin de `Sort()` à chaque ajout),
> - un **accès par clé** performant même sur de grandes collections,
> - une suppression sans décalage (contre `O(n)` pour `List.RemoveAt(0)`).

# 5. O(n) : le parcours complet

Chaque élément doit être visité au moins une fois. Aucune structure ne peut y échapper dès que l'opération concerne **tous** les éléments.

```csharp
List<Article> lesArticles = new();

foreach (Article a in lesArticles) { ... }             // O(n)

lesArticles.Contains(a);                                // O(n) : parcours complet
lesArticles.IndexOf(a);                                 // O(n)
lesArticles.Find(x => x.Reference == reference);        // O(n)
lesArticles.RemoveAt(0);                                 // O(n) : décalage de tous les suivants
```

> **Cas du `List.RemoveAt(0)`** : supprimer en tête oblige à décaler tous les éléments suivants → `O(n)`. Insérer en fin de liste et supprimer en fin de liste restent, eux, en O(1) amorti. C'est un piège classique dans les files d'attente (`Queue<T>` existe précisément pour ça).

## O(n) dans la gestion d'un magasin

```csharp
// Recherche par référence dans une List<Article> : O(n), pas d'autre façon
Article? a = lesArticles.FirstOrDefault(x => x.Reference == reference);

// Sélectionner tous les articles dont la désignation contient « patin » : O(n), inévitable
var resultat = lesArticles.Where(x => x.Designation.Contains(valeur)).ToList();
```

> **À retenir** : pour une recherche par un critère quelconque (désignation, prix, contenu), O(n) est toujours **optimal** : il faut inspecter chaque élément. Choisir un dictionnaire n'aide pas dans ce cas ; sert comme clé ce que l'on cherche vraiment (une référence, un code, un identifiant).

# 6. O(n) et O(log n) comparés sur les structures C# usuelles

Complexité en moyenne des principales opérations :

| **Structure**                    | **Accès par clé/index** | **Recherche d'un objet** | **Ajout**        | **Suppression**  | **Ordre garanti**  |
| -------------------------------- | ----------------------- | ------------------------ | ---------------- | ---------------- | ------------------ |
| `List<T>`                        | O(1) à l'index          | O(n)                     | O(1) amorti (fin) | O(n)            | Ordre d'insertion  |
| `Dictionary<K, V>`               | O(1) en moyenne         | O(1) par clé, O(n) par valeur | O(1) amorti | O(1) en moyenne | Aucun              |
| `SortedDictionary<K, V>`         | **O(log n)** par clé    | O(1) par clé, O(n) par valeur | **O(log n)** | **O(log n)**    | **Tri par clé**    |
| `SortedList<K, V>`               | O(log n) à l'index      | O(1) par clé              | O(n) (insertion dans tableau) | O(n) | Tri par clé |
| `SortedList<T>` (ensemble)       | ―                       | O(log n)                  | O(log n)         | O(log n)        | Tri                |
| `Queue<T>` / `Stack<T>`          | ―                       | O(n)                      | O(1) (enqueue/push) | O(1) (dequeue/pop) | Ordre FIFO / LIFO |

> **Choisir sa structure en une ligne** :
> - accéder par **position numérique** → `List<T>` (O(1)) ;
> - accéder par **identifiant** sans souci d'ordre → `Dictionary<K, V>` (O(1)) ;
> - accès par identifiant **et** parcourir toujours dans l'ordre des clés → `SortedDictionary<K, V>` (O(log n)) ;
> - parcourir et insérer souvent au milieu → le tableau `List<T>` O(n) à l'insertion, ou une structure `LinkedList` pour un `O(1)` à l'insertion au prix de l'accès par index devenu O(n).

# 7. O(n²) et au-delà : le mur

Un coût quadratique vient presque toujours d'une **boucle dans une boucle** : pour chaque élément (n itérations), on re-parcourt les n éléments.

```csharp
// ⚠️ O(n²) : recherche répétée à l'intérieur d'une boucle
foreach (Article a in lesArticles) {                 // n itérations
    Article? autre = lesArticles                     // O(n) interne => total O(n²)
        .FirstOrDefault(x => x.Reference == a.Reference);
}

```

```csharp
// ✅ O(n) : on prépare d'abord un dictionnaire (n), puis chaque accès est O(1)
Dictionary<int, Article> index = lesArticles.ToDictionary(a => a.Reference);

foreach (Article a in lesArticles) {
    Article? autre = index.GetValueOrDefault(a.Reference);
}
```

Ce motif (**indexer d'abord, accès O(1) ensuite**) est la réponse la plus courante pour transformer un O(n²) en O(n) ; le prix à payer est la mémoire du dictionnaire (O(n) d'espace). C'est aussi l'histoire du `SortedDictionary` : sur un million de rayons, le passage de `List.Find` (O(n), ≈ 500 000 comparaisons en moyenne) à `TryGetValue` en O(log n) (≈ 20 descentes d'arbre) réduit le travail de plusieurs ordres de grandeur.

> **À retenir** : l'ordre de classement des complexités est ce que l'on retiendra en design :
>
> `O(1)` < `O(log n)` < `O(n)` < `O(n log n)` < `O(n²)` < `O(2ⁿ)`
>
> et pour les petites collections (moins de ~20 éléments), toutes ces différences se lisent difficilement au chrono : la simplicité du code prime. Les choix de structure ne deviennent critiquement importants qu'à grande échelle.