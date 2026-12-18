# L'Héritage et le Polymorphisme en C#

# 1. Définition de l'héritage

L’**héritage** est le mécanisme de Programmation Orientée Objet (POO) par lequel une **classe dérivée** (appelée aussi *classe fille* ou *sous-classe*) hérite des données (champs, propriétés) et des comportements (méthodes) d'une **classe de base** (appelée aussi *classe mère* ou *classe parente*).

* Il s'agit de la traduction technique des concepts de **généralisation** et de **spécialisation** issus de la modélisation (UML / Merise).
* L'héritage favorise la **réutilisation du code** et évite la duplication.

Dans une classe dérivée, on peut :
* **Ajouter** de nouvelles propriétés, de nouveaux champs et de nouvelles méthodes.
* **Redéfinir** (`override`) ou **masquer** (`new`) des membres existants de la classe de base.

## Propriété essentielle : Substitution (Principe de Liskov)

Un objet d'une classe dérivée **est aussi** un objet de sa classe de base (relation *"est un"* / *is-a*).
* On peut donc affecter une instance d'une classe dérivée dans une variable typée avec la classe de base (**upcasting**, implicite et toujours sûr).
* **L'inverse est faux :** une variable de type enfant ne peut pas recevoir directement un objet parent, sauf si cette référence parente pointe en réalité vers une instance enfant. Dans ce cas, un **cast explicite** (*downcasting*) est nécessaire.

## Exemple pratique

Soit `Article` la classe de base (`Reference`, `Designation`, `Prix`) et `ArticleSolde` la classe dérivée ajoutant `TauxRemise` :

```csharp
Article art1 = new Article(1, "Article A", 14.99m);
ArticleSolde artS1 = new ArticleSolde(2, "Article B", 20.00m, 0.10m);

// Upcasting : accepté implicitement (un ArticleSolde est un Article)
Article art3 = artS1; 

// Refusé à la compilation : un Article n'est pas forcément un ArticleSolde
// ArticleSolde artS2 = art1; 

// Lève une exception InvalidCastException à l'exécution car art1 n'est pas un ArticleSolde
// ArticleSolde artS2 = (ArticleSolde)art1; 

// Downcasting accepté : art3 est typé Article mais contient bien en mémoire un ArticleSolde
ArticleSolde artS2 = (ArticleSolde)art3; 
```

# 2. Constructeurs d'une classe dérivée (`: base(...)`)

Les constructeurs ne sont pas hérités automatiquement, mais le constructeur d'une classe dérivée s'appuie généralement sur celui de la classe de base grâce au mot-clé **`base`**.

```csharp
public NomClasseDerivee(Type param1, Type param2) : base(param1)
{
    // Initialisation des membres spécifiques à la classe dérivée
}
```

> **Note :** Si vous omettez `: base(...)`, le compilateur appelle automatiquement le **constructeur par défaut sans paramètre** (`public ClasseBase()`) de la classe parente. Si la classe de base définit uniquement des constructeurs avec paramètres, vous devez obligatoirement appeler l'un d'eux via `: base(...)`.

## Exemple complet (Constructeurs standards et par copie)

```csharp
public class Article : IComparable<Article>
{
    public static decimal TauxTva { get; set; } = 0.20m;

    public int Reference { get; set; }
    public string Designation { get; set; }
    private decimal prixHT;

    public virtual decimal Prix
    {
        get => Math.Round(prixHT * (1 + TauxTva), 2);
        set => prixHT = value;
    }

    // Constructeur par défaut
    public Article() { }

    // Constructeur d'initialisation
    public Article(int reference, string designation, decimal prix)
    {
        Reference = reference;
        Designation = designation;
        Prix = prix;
    }

    // Constructeur par copie (appelle le constructeur d'initialisation via : this)
    public Article(Article a) : this(a.Reference, a.Designation, a.prixHT) { }

    public int CompareTo(Article? other) => Reference.CompareTo(other?.Reference);

    public override string ToString() =>
        $"{Reference,6}    {Designation,-40}  {Prix,6:0.00}";
}

public class ArticleSolde : Article
{
    public decimal TauxRemise { get; set; }

    public ArticleSolde() { }

    public ArticleSolde(int reference, string designation, decimal prix, decimal tauxRemise)
        : base(reference, designation, prix)
    {
        TauxRemise = tauxRemise;
    }

    public ArticleSolde(Article a, decimal tauxRemise)
        : base(a)
    {
        TauxRemise = tauxRemise;
    }

    public ArticleSolde(ArticleSolde a)
        : base(a)
    {
        TauxRemise = a.TauxRemise;
    }
}
```

# 3. La visibilité et l'encapsulation (`protected`)

L'héritage introduit le modificateur d'accès **`protected`** (protégé) :
* **Depuis l'extérieur** (code client manipulant un objet), un membre `protected` est **inaccessible** (comme s'il était `private`).
* **Depuis une classe dérivée**, un membre `protected` est **accessible** directement (comme s'il était `public`).

## Tableau récapitulatif des accès

## Depuis le code interne d'une classe dérivée :
| Cible | Membres accessibles | Membres inaccessibles |
| :--- | :--- | :--- |
| **Sa propre classe** | Tous (`public`, `protected`, `private`, `internal`) | Aucun |
| **Sa classe de base** | `public`, `protected` (et `internal` si même assembly) | `private` |
| **Ses ancêtres** | `public` et `protected` non masqués | `private` |

## Depuis un objet instancié (code externe) :
| Cible | Membres accessibles | Membres inaccessibles |
| :--- | :--- | :--- |
| **Sa classe** | `public` | `protected`, `private` |
| **Sa classe de base / ancêtres** | `public` non masqués | `public` masqués, `protected`, `private` |

> **Bonne pratique :** Si les données de la classe de base sont exposées via des propriétés (`public` ou `protected`), il est préférable de laisser les champs sous-jacents en `private` afin de garantir l'encapsulation et la validation des données.

# 4. Le Polymorphisme (`virtual` / `override`)

Le **polymorphisme** permet à une même méthode ou propriété d'adopter un comportement différent selon la classe réelle de l'objet qui l'exécute.

* Le choix de la méthode exécutée se fait **dynamiquement à l'exécution** (*late binding*), en fonction du **type réel** de l'instance en mémoire (et non du type de la variable qui la référence).
* Toutes les classes en C# héritent de `System.Object`, ce qui permet par exemple de redéfinir `ToString()`, `Equals()` ou `GetHashCode()`.

## Mise en œuvre en C#

1. **Dans la classe de base :** marquer le membre avec le mot-clé **`virtual`** pour autoriser sa redéfinition.
2. **Dans la classe dérivée :** marquer le membre avec le mot-clé **`override`** en conservant exactement la même signature (nom, type de retour, paramètres).
3. Utiliser **`base.NomMembre`** dans la classe dérivée si l'on souhaite réutiliser le calcul ou le comportement d'origine du parent.

```csharp
public class ArticleSolde : Article
{
    public decimal TauxRemise { get; set; }

    // Redéfinition polymorphique de la propriété Prix
    public override decimal Prix => Math.Round(base.Prix * (1 - TauxRemise), 2);
}
```

## Démonstration du comportement polymorphique :
```csharp
Article a = new ArticleSolde(2, "Clavier", 100.00m, 0.20m);
// Bien que la variable 'a' soit déclarée de type Article, 
// c'est la propriété Prix de ArticleSolde qui est appelée (affiche 80,00) :
Console.WriteLine(a.Prix); 
```

# 5. Le masquage de membre / Shadowing (`new`)

Le **masquage** (*shadowing*) consiste à déclarer dans une classe dérivée un membre portant le même nom qu'un membre de la classe de base en utilisant le mot-clé **`new`**, **sans** que celui-ci soit marqué `virtual` dans le parent.

* Contrairement à `override`, le masquage **brise le polymorphisme**.
* Le choix de la méthode appelée est résolu **statiquement à la compilation** (*early binding*) en fonction du **type déclaré de la variable**.

```csharp
public class Article
{
    public decimal Prix { get; set; } // Non virtual !
}

public class ArticleSolde : Article
{
    public decimal TauxRemise { get; set; }

    // Masquage avec le mot-clé 'new'
    public new decimal Prix => base.Prix * (1 - TauxRemise);
}
```

## Conséquence :
```csharp
ArticleSolde artS = new ArticleSolde { Prix = 100m, TauxRemise = 0.20m };
Article artRef = artS;

Console.WriteLine(artS.Prix);   // Affiche 80 (appelle ArticleSolde.Prix)
Console.WriteLine(artRef.Prix); // Affiche 100 (appelle Article.Prix car artRef est typé Article !)
```

> **Quand l'utiliser ?** Uniquement lorsque vous héritez d'une classe issue d'une bibliothèque externe dont vous ne pouvez pas modifier le code source pour ajouter `virtual`.

## Tableau comparatif : Redéfinition vs Masquage

| Critère | Redéfinition (`override`) | Masquage (`new`) |
| :--- | :--- | :--- |
| **Polymorphisme** | **Oui** : dépend du type réel de l'objet en mémoire. | **Non** : dépend du type déclaré de la variable. |
| **Résolution** | Dynamique (à l'exécution). | Statique (à la compilation). |
| **Mots-clés requis** | `virtual` (ou `abstract`) dans la base, `override` dans la dérivée. | Aucun dans la base, `new` dans la dérivée. |
| **Accès au parent** | `base.Membre` | `base.Membre` |
| **Usage recommandé** | **Standard** pour spécialiser un comportement. | **Exceptionnel** (classes tierces non modifiables). |

---

# 6. Vérification et conversion de type à l'exécution (`is`, `as`, `GetType`)

Lorsqu'on parcourt une collection hétérogène (ex. `List<Article>` contenant à la fois des `Article` et des `ArticleSolde`), il est parfois nécessaire d'accéder à un membre propre à la classe dérivée (comme `TauxRemise`).

## Solution 1 : L'opérateur `is` et le *Pattern Matching* (Recommandé)

L'opérateur `is` vérifie si un objet est compatible avec un type donné (incluant ses classes parentes) et permet de le convertir directement dans une nouvelle variable typée :

```csharp
foreach (Article a in panier)
{
    // Vérifie le type réel et déclare automatiquement la variable 'aS' de type ArticleSolde
    if (a is ArticleSolde aS)
    {
        Console.WriteLine($"{aS.Designation} (Remise {aS.TauxRemise:P0}) : {aS.Prix} €");
    }
    else
    {
        Console.WriteLine($"{a.Designation} : {a.Prix} €");
    }
}
```

> **Attention à l'ordre des tests :** Un `ArticleSolde` **est** un `Article`. Si vous testez `if (a is Article)` avant `if (a is ArticleSolde)`, le premier test sera toujours vrai. Il faut toujours tester du type **le plus spécifique au plus général**.

## Solution 2 : L'opérateur `as`

Tente une conversion et retourne `null` si l'objet n'est pas du type attendu (évite de lever une exception) :

```csharp
ArticleSolde? aS = a as ArticleSolde;
if (aS != null)
{
    Console.WriteLine(aS.TauxRemise);
}
```

## Solution 3 : La méthode `GetType()`

Compare le type exact de l'instance (sans tenir compte de la hiérarchie d'héritage) :

```csharp
if (a.GetType() == typeof(ArticleSolde))
{
    // Vrai uniquement si 'a' est exactement une instance de ArticleSolde (et pas d'une sous-classe)
}
```

# 7. Classes abstraites et Interfaces

## La classe abstraite (`abstract`)

Une **classe abstraite** est une classe incomplète qui ne peut pas être instanciée directement avec `new`. Elle sert de socle commun à ses classes dérivées.
* Elle peut contenir des attributs, des constructeurs, des méthodes implémentées **et** des **méthodes abstraites** (déclarées sans corps avec `abstract`).
* Toute classe concrète héritant d'une classe abstraite **doit obligatoirement** implémenter (`override`) toutes ses méthodes abstraites.

```csharp
public abstract class MoyenPaiement
{
    public decimal Montant { get; set; }

    // Méthode abstraite : signature uniquement, implémentation obligatoire chez les enfants
    public abstract bool ExecuterPaiement();
}

public class PaiementCarte : MoyenPaiement
{
    public override bool ExecuterPaiement()
    {
        // Logique spécifique au paiement par carte
        return true;
    }
}
```

## L'interface (`interface`)

Une **interface** définit un **contrat de service** (une API) : elle liste des signatures de méthodes et de propriétés sans état (pas de champs d'instance) qu'une classe s'engage à fournir.
* Par convention, son nom commence par un **`I`** majuscule (ex. `IComparable`, `IDisposable`, `IExportable`).
* Une classe qui implémente une interface doit fournir le code de tous ses membres.

## Pourquoi distinguer Classe Abstraite et Interface ?

| Critère | Classe Abstraite (`abstract class`) | Interface (`interface`) |
| :--- | :--- | :--- |
| **Rôle principal** | **Factoriser du code** et partager un état commun. | **Définir un contrat de capacités** (ce que l'objet sait faire). |
| **Relation** | *"Est un"* (*is-a*). | *"Sait faire / Est capable de"* (*can-do*). |
| **Héritage multiple** | **Non** : une classe C# ne peut hériter que d'**une seule** classe mère. | **Oui** : une classe peut implémenter **plusieurs** interfaces simultanément. |

# 8. Synthèse des mots-clés C# liés à l'héritage

| Concept / Action | Syntaxe C# |
| :--- | :--- |
| **Déclarer une classe dérivée** | `public class Enfant : Parent` |
| **Appeler le constructeur parent** | `public Enfant(...) : base(...)` |
| **Membre accessible aux enfants uniquement** | `protected Type NomMembre;` |
| **Autoriser la redéfinition** | `public virtual Type NomMethode()` |
| **Redéfinir dynamiquement (Polymorphisme)** | `public override Type NomMethode()` |
| **Appeler l'implémentation du parent** | `base.NomMethode()` |
| **Masquer statiquement (à éviter)** | `public new Type NomMethode()` |
| **Tester et convertir le type réel** | `if (objet is ClasseDerivee variable)` |
| **Déclarer une classe non instanciable** | `public abstract class NomClasse` |
| **Imposer une méthode aux enfants** | `public abstract Type NomMethode();` |
| **Interdire l'héritage d'une classe** | `public sealed class NomClasse` |
| **Interdire la redéfinition d'une méthode** | `public sealed override Type NomMethode()` |