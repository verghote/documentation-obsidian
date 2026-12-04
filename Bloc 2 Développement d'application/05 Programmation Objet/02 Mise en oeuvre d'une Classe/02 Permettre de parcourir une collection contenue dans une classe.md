Dans cette documentation, nous partons d'une classe `Slam` qui contient une collection d'objets `Etudiant` (stockée dans l'attribut `lesEtudiants`). L'objectif est de permettre de parcourir ces étudiants depuis l'extérieur d'un objet `Slam`, tout en découvrant les différentes approches, leurs pièges et leurs solutions robustes.

Les classes de base utilisées pour nos exemples :

```C#
public class Etudiant
{
    public string Nom { get; set; }
    public string Prenom { get; set; }
}

public class Slam
{
    public string Nom { get; }
    private List<Etudiant> lesEtudiants = new();

    public Slam(string nom) => Nom = nom;

    public void ajouterEtudiant(Etudiant e) => lesEtudiants.Add(e);
}
```
## 0. Le problème de départ : l'impossibilité de parcourir l'objet directement

Dans la version de base ci-dessus, si un utilisateur essaie de parcourir les étudiants directement depuis une instance de `Slam` avec un `foreach` :



```C#
Slam maClasse = new Slam("BTS SIO 1");
// ... ajout d'étudiants ...

// ❌ ERREUR DE COMPILATION : 'Slam' ne contient pas de définition pour 'GetEnumerator'
foreach (Etudiant e in maClasse) 
{
    Console.WriteLine(e.Nom);
}
```

Le compilateur refuse car la classe `Slam` n'est pas reconnue comme une collection et ne sait pas comment s'énumérer.

## 1. Première solution : l'accesseur `get` direct (et son inconvénient critique)

Pour permettre d'accéder aux étudiants, une première idée consiste à exposer la liste via une propriété en lecture seule (uniquement un `get`) :

```C#
public class Slam
{
    public string Nom { get; }
    private List<Etudiant> lesEtudiants = new();

    public Slam(string nom) => Nom = nom;

    public void ajouterEtudiant(Etudiant e) => lesEtudiants.Add(e);

    // Propriété exposant directement la liste
    public List<Etudiant> LesEtudiants => lesEtudiants;
}
```

### ⚠️ L'inconvénient majeur (La faille d'encapsulation)

Bien que la propriété soit en « lecture seule » au sens où l'on ne peut pas réassigner une nouvelle liste à `LesEtudiants`, **le contenu de la liste reste modifiable de l'extérieur**.

N'importe quel utilisateur de ta classe peut contourner l'encapsulation et détruire ou modifier les données internes :

```C#
Slam maClasse = new Slam("BTS SIO 1");
// L'utilisateur peut modifier la collection interne directement !
maClasse.LesEtudiants.Add(new Etudiant { Nom = "Hacker", Prenom = "Malveillant" });
maClasse.LesEtudiants.Clear(); // Vide toute la collection !
```

## 2. Utiliser `IEnumerable<T>` et la méthode historique avec `yield`

Pour empêcher la modification tout en permettant le parcours, on masque le type concret `List<T>` derrière l'interface `IEnumerable<T>`.

La méthode historique (et très pédagogique) consiste à utiliser l'instruction `yield return` :

```C#
public class Slam
{
    public string Nom { get; }
    private List<Etudiant> lesEtudiants = new();

    public Slam(string nom) => Nom = nom;

    public void ajouterEtudiant(Etudiant e) => lesEtudiants.Add(e);

    // Exposition via yield return
    public IEnumerable<Etudiant> getLesEtudiants()
    {
        foreach (var etudiant in lesEtudiants)
        {
            yield return etudiant;
        }
    }
}
```

- **Fonctionnement :** `yield return` génère un énumérateur de façon paresseuse (_lazy evaluation_). L'appelant peut lire les éléments un par un avec un `foreach`, mais ne possède plus de méthode `Add`, `Remove` ou `Clear`.

Il faut cependant, il faut préciser quelque chose :

`IEnumerable<T>` n'est pas une garantie d'immutabilité.

Il empêche simplement l'utilisateur de modifier directement la collection à travers cette interface.

Par exemple :

```C#
IEnumerable<Etudiant> etudiants = maClasse.GetLesEtudiants();
```

L'utilisateur ne peut pas appeler `Add()` ou `Clear()` sur cette référence.

Mais il peut toujours modifier les objets `Etudiant` eux-mêmes :

```C#
foreach (Etudiant e in etudiants)
{
    e.Nom = "Modification";
}
```

## 3. Les autres écritures modernes avec `IEnumerable<T>`

Selon les versions et les préférences, on peut écrire la même chose plus simplement :

**Expression-bodied member :** Puisqu'une `List<T>` implémente déjà `IEnumerable<T>`, on peut renvoyer directement la référence :

```C#
public IEnumerable<Etudiant> Etudiants => lesEtudiants;
```
## 4. Faire de la classe `Slam` elle-même une collection (`IEnumerable<T>`)

C'est l'approche où **la classe `Slam` se comporte directement comme une liste d'étudiants** sans passer par une sous-propriété :


```C#
using System.Collections;

public class Slam : IEnumerable<Etudiant>
{
    public string Nom { get; }
    private List<Etudiant> lesEtudiants = new();

    public Slam(string nom) => Nom = nom;

    public void ajouterEtudiant(Etudiant e) => lesEtudiants.Add(e);

    // Implémentation de IEnumerable<Etudiant> pour parcourir le Slam directement
    public IEnumerator<Etudiant> GetEnumerator() 
        => lesEtudiants.GetEnumerator();

    IEnumerator IEnumerable.GetEnumerator() 
        => GetEnumerator();
}
```

+ IEnumerable représente la possibilité de parcourir les éléments.
+ IEnumerator représente le mécanisme permettant de parcourir ces éléments un par un.

Cette approche est particulièrement pertinente lorsque parcourir directement l'objet a un sens dans le modèle métier.

Par exemple, un `Slam` qui représente un groupe d'étudiants peut naturellement être parcouru.

En revanche, si la collection n'est qu'une propriété parmi d'autres de `Slam`, une propriété `Etudiants` est souvent plus explicite.

Utilisation :

```C#
foreach (Etudiant e in maClasse) // On parcourt directement l'objet maClasse
{
    Console.WriteLine(e.Nom);
}
```

## 5. La dernière possibilité : `IReadOnlyList<T>` / `ReadOnlyCollection<T>`

La solution la plus robuste pour exposer proprement une collection via une propriété consiste à utiliser **`IReadOnlyList<T>`** combinée avec la méthode `.AsReadOnly()` :

```C#
public class Slam
{
    public string Nom { get; }
    private List<Etudiant> lesEtudiants = new();

    public Slam(string nom) => Nom = nom;

    public void ajouterEtudiant(Etudiant e) => lesEtudiants.Add(e);

    // On expose une interface en lecture seule avec un accès par index sécurisé
    public IReadOnlyList<Etudiant> Etudiants => lesEtudiants.AsReadOnly();
}
```

Utilisation :

```C#
Slam maClasse = new Slam("BTS SIO 1"); 
maClasse.ajouterEtudiant(new Etudiant { Nom = "Dupont", Prenom = "Alice" }); 

// 1. On peut parcourir facilement avec un foreach classique grâce à la propriété 
foreach (Etudiant e in maClasse.Etudiants) { 
  Console.WriteLine(e.Nom); 
} 

// 2. On peut compter et accéder par index en toute sécurité 
int nb = maClasse.Etudiants.Count; 
Etudiant premier = maClasse.Etudiants[0]; 

// 3. ❌ IMPOSSIBLE de tricher de l'extérieur (provoquera une erreur) : 
maClasse.Etudiants.Add(...); 
// Erreur de compilation : la méthode Add n'existe pas sur IReadOnlyList
```
### Pourquoi c'est une excellente approche ?

1. **Sécurité totale :** L'objet retourné est une vue en lecture seule (`ReadOnlyCollection<T>`). Toute tentative d'ajouter ou de supprimer un élément depuis l'extérieur déclenchera une exception à l'exécution (`NotSupportedException`).
    
2. **Accès par index et propriété `.Count` :** Contrairement à un simple `IEnumerable<T>` (qui oblige à parcourir toute la séquence du début à chaque fois pour compter ou chercher), `IReadOnlyList<T>` permet de cibler un élément directement via son index (ex. `maClasse.Etudiants`) et d'utiliser `.Count` de manière performante sans parcourir la collection.