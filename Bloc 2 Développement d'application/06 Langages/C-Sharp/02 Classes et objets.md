## Introduction : Fondamentaux de la Programmation Orientée Objet (POO)

La POO a pour but de concevoir des composants logiciels réutilisables. Au lieu d'écrire des séquences d'instructions monolithiques, l'application est pensée comme un assemblage d'objets autonomes qui interagissent entre eux. Les piliers fondamentaux reposent sur :

1. **L'Encapsulation :** Le principe de regrouper les données (attributs) et les traitements (méthodes) au sein d'une même structure (la classe), tout en masquant l'état interne de l'objet pour le protéger des modifications corrompues ou non autorisées de l'extérieur.
    
2. **État et Comportement :** Un objet possède un état (ses attributs à un instant donné) et un comportement (ses méthodes qui permettent de faire évoluer cet état ou d'interagir avec d'autres objets).
    
## 1. Conventions de Nommage (Spécificité BTS SIO)

⚠️ Particularité importante en BTS SIO : bien que les standards officiels du langage C# préconisent le `PascalCase` pour les méthodes (ex : `CalculerTotal()`), les sujets et attendus en BTS SIO utilisent traditionnellement le `camelCase` pour les méthodes (ex : `calculerTotal()`). Soyez vigilants et adaptez-vous aux consignes de vos enseignants ou des sujets d'examen.

|**Élément**|**Convention**|**Exemple**|
|---|---|---|
|Classes, Interfaces, Enums|`PascalCase` (première lettre en majuscule)|`Article`, `IComparable`|
|Propriétés C# (moderne)|`PascalCase`|`Prix`, `Designation`|
|Méthodes et Accesseurs|`camelCase` (spécificité BTS SIO)|`getPrix()`, `calculerMontant()`|
|Attributs privés (Champs)|`camelCase` ou `_camelCase`|`reference`, `_reference`|
|Paramètres et variables locales|`camelCase`|`nouveauPrix`, `taux2`|

## 2. Structure Générale d'une Classe

Voici la structure de référence d'une classe complète en C# regroupant l'ensemble des bonnes pratiques :

```C#
using System.Diagnostics.CodeAnalysis;

namespace Metier
{
    public class Article : IComparable<Article>
    {
        // 1. Attributs statiques (portée classe)
        private static double tauxTVA = 20.0;

        // 2. Attributs d'instance (privés et sécurisés)
        private readonly int reference;
        private string designation;
        private decimal prix;
        private List<string> historiqueModifications = new();

        // 3. Constructeur par défaut et initialisation
        public Article() { }

        [SetsRequiredMembers]
        public Article(int reference, string designation, decimal prix)
        {
            Reference = reference;
            Designation = designation;
            Prix = prix;
        }

        // 4. Propriétés (Encapsulation moderne)
        public required int Reference { get; init; }
        public required string Designation { get; set; }
        
        public decimal Prix
        {
            get => prix;
            set => prix = value >= 0 ? value : throw new ArgumentException("Le prix ne peut pas être négatif.");
        }

        // 5. Méthodes métier
        public void appliquerRemise(decimal pourcentage)
        {
            if (pourcentage > 0 && pourcentage <= 100)
                prix -= prix * (pourcentage / 100m);
        }

        // 6. Égalité et Opérateurs
        public override bool Equals(object? obj) => obj is Article article && reference == article.reference;
        public override int GetHashCode() => HashCode.Combine(reference);
        public static bool operator ==(Article? a1, Article? a2) => ReferenceEquals(a1, a2) || (a1 is not null && a1.Equals(a2));
        public static bool operator !=(Article? a1, Article? a2) => !(a1 == a2);

        // 7. Tri naturel (IComparable)
        public int CompareTo(Article? other) => other is null ? 1 : reference.CompareTo(other.reference);
    }
}
```

## 3. Les Attributs (Champs / Fields)

Les attributs stockent l'état brut de l'objet. Pour garantir l'encapsulation, ils doivent toujours être déclarés en `private`.

- **Le modificateur `readonly` :** Utilisé pour les données immuables après la création de l'objet (comme la référence unique d'un article). Une fois le constructeur exécuté, la valeur ne peut plus jamais être modifiée.
    
- **Les attributs statiques (`static`) :** Ils appartiennent à la classe elle-même et non à une instance particulière. Ils sont partagés par l'ensemble des objets créés à partir de cette classe (ex : un taux de TVA commun à tous les articles).
    
- **Initialisation directe :** Initialiser un attribut à sa déclaration (ex : `private List<string> historique = new();`) garantit qu'il disposera d'une référence valide en mémoire dès la construction de l'objet, évitant ainsi les redoutables exceptions de type `NullReferenceException`.
## 4. Les Constructeurs et l'Instanciation

Le constructeur est une méthode spéciale qui porte le même nom que la classe, ne possède aucun type de retour (pas même `void`), et s'exécute automatiquement lors de l'instanciation (`new`). Son rôle unique est d'initialiser l'état de l'objet.

### A. Constructeur principal et chaînage (`this`)

Il est possible de surcharger les constructeurs pour proposer différentes signatures :

```C#
public Article(int reference, string designation, decimal prix, int quantite)
{
    this.reference = reference;
    this.designation = designation;
    this.prix = prix;
}

// Surcharge déléguant l'initialisation au constructeur principal via le mot-clé this
public Article(int reference, string designation) 
    : this(reference, designation, 0m) { }
```

### B. Les initialiseurs d'objets `{ }`

Introduits pour éviter la multiplication des constructeurs, ils permettent d'instancier une classe tout en assignant directement la valeur de ses propriétés publiques :

```C#
Article monArticle = new Article 
{
    Reference = 101,
    Designation = "Souris sans fil"
};
```

- **Le piège technique :** Si vous écrivez un constructeur personnalisé, le constructeur par défaut sans paramètre disparaît. Pour réutiliser l'initialiseur d'objet tout en conservant un constructeur avec paramètres, vous devez explicitement réécrire le constructeur sans paramètre `public Article() { }` et décorer le constructeur principal avec l'attribut `[SetsRequiredMembers]`.
## 5. Encapsulation : Accesseurs Traditionnels et Propriétés

### A. Les accesseurs traditionnels (`get...` et `set...`)

Avant l'apparition des propriétés, l'encapsulation passait par des méthodes explicites :

- Les **getters** (`getPrix()`) permettent de lire la valeur d'un attribut privé.
- Les **setters** (`setPrix(...)`) permettent de modifier l'attribut tout en contrôlant la validité de la donnée.
### B. Les propriétés C# (`get` et `set`) et les exceptions

Les propriétés combinent la syntaxe fluide d'un accès direct (`monArticle.Prix = 50;`) tout en exécutant en arrière-plan la logique de contrôle.

- **Le rôle des exceptions (`throw new ArgumentException`) :** Contrairement à un setter qui retourne un booléen de succès ou d'échec souvent omis par le développeur, l'affectation d'une propriété lève une exception en cas de valeur invalide. Cela stoppe net l'exécution pour empêcher l'objet de se retrouver dans un état corrompu.

```C#
public decimal Prix
{
    get => prix;
    set 
    {
        if (value >= 0) prix = value;
        else throw new ArgumentException("Le prix ne peut pas être négatif.");
    }
}
```
### C. Variantes avancées des propriétés automatiques

- `private set;` : Lecture libre de l'extérieur, modification restreinte à l'intérieur de la classe.
- `init;` : Immuable après création (valeur assignable uniquement dans le constructeur ou l'initialiseur d'objet).
- `required;` : Force le développeur à renseigner impérativement cette propriété lors de l'instanciation.
## 6. Gestion de la Nullité (`?` et `!`)

Depuis .NET 6+, les _Nullable Reference Types_ sont activés par défaut. Le compilateur analyse et traque les risques de `NullReferenceException`.

- **Le point d'interrogation sur un type (`?`) :** Indique explicitement qu'une variable ou un champ _peut_ valoir `null` (ex : `string? description`). Sans lui, le compilateur émet un avertissement si on lui assigne `null`.
    
- **L'opérateur de tolérance de nullité (`!`) :** Permet de dire au compilateur « _je sais que cette expression peut sembler nulle, mais je t'assure qu'elle ne l'est pas ici_ » (souvent utilisé lors de l'initialisation différée).
    
- **L'opérateur de navigation conditionnelle (`?.`) :** Permet d'éviter les plantages lors de l'accès à un membre potentiellement nul (ex : `int? longueur = article?.Designation?.Length;`).
## 7. Utilisation de `var` pour la déclaration implicite

Le mot-clé `var` permet de déclarer une variable dont le type est déterminé par le compilateur à partir de la valeur assignée (partie droite de l'affectation). Le typage reste **statique et fort**.

- **Quand l'utiliser ?**
    - Pour alléger le code lorsque le type est long, complexe et rendu évident par l'initialisation.
    - Par obligation, lorsque le type est anonyme ou généré par une requête LINQ.

```C#
var liste = new List<int>(); // Évident : List<int>
var d = new Dictionary<string, List<Dictionary<int, string>>>();
```
## 8. Les Méthodes Métier

Elles définissent le comportement dynamique de l'objet et encapsulent la logique applicative (calculs, modifications de l'état interne, règles de gestion) :

```C#
public void appliquerRemise(decimal pourcentage)
{
    if (pourcentage > 0 && pourcentage <= 100)
    {
        prix -= prix * (pourcentage / 100m);
    }
}
```
## 9. Égalité d'Objets et Surcharge des Opérateurs (`==` et `!=`)

Par défaut, la comparaison de deux objets avec l'opérateur `==` compare leurs adresses mémoire. Pour comparer leur contenu métier, il faut redéfinir `Equals()` et `GetHashCode()`, puis surcharger explicitement les opérateurs `==` et `!=`.
## 10. Tri des Objets : L'interface `IComparable<T>`

Pour qu'une collection (`List<Article>`) sache se trier automatiquement lors de l'appel de la méthode `.Sort()`, la classe doit implémenter l'interface `IComparable<T>` et définir son tri naturel via `CompareTo()` :

```C#
public int CompareTo(Article? other)
{
    if (other is null) return 1;
    return reference.CompareTo(other.reference);
}
```
## 11. Consommation de la Classe (Côté Client)

Une fois la classe conçue, voici comment l'utiliser depuis un programme principal (`Program.cs`) :

```C#
using System;
using Metier;

class Program
{
    static void Main()
    {
        try
        {
            // Instanciation avec l'initialiseur d'objet
            Article monArticle = new Article 
            {
                Reference = 42,
                Designation = "Clavier mécanique",
                Prix = 79.99m
            };

            // Utilisation d'une méthode métier
            monArticle.appliquerRemise(10);
            Console.WriteLine($"Prix après remise : {monArticle.Prix} €");

            // Déclenchement volontaire d'une exception de validation
            monArticle.Prix = -10m;
        }
        catch (ArgumentException ex)
        {
            Console.WriteLine($"Erreur de validation : {ex.Message}");
        }
    }
}
```

## 12. Visualisation : Diagramme de Classes (Visual Studio)

Pour visualiser graphiquement l'architecture de vos classes sous Visual Studio :

1. Faites un clic droit sur le projet de bibliothèque de classes, puis **Ajouter** > **Nouvel élément** > **Diagramme de classe**.
    
2. Glissez-déposez les classes depuis l'Explorateur de solutions sur le canevas.
    
3. Pour afficher les associations ou relations de collection, faites un clic droit sur un membre de la classe > **Afficher en tant d'association**.