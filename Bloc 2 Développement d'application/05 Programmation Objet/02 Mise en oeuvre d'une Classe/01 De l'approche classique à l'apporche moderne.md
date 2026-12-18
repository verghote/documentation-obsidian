

Ce document présente la transition de la classe `CompteBancaire` à travers 4 versions successives. L'objectif est de comprendre comment C# simplifie le code, renforce l'encapsulation et s'adapte aux pratiques de développement modernes.
# Version 1 : L'approche classique (Style orienté objet traditionnel / Java)

Dans cette première version, la classe utilise des **attributs privés** accompagnés de **méthodes d'accès explicites** (les getters et setters).
###  Les caractéristiques

- **Encapsulation manuelle :** Les données (`numero`, `titulaire`, `solde`, `limiteDecouvert`) sont masquées en `private`.
    
- **Méthodes d'accès :** Pour lire une valeur, on appelle une méthode `getNumero()` ; pour la modifier, on appelle une méthode `setLimiteDecouvert(...)`.

```C#
 public decimal getLimiteDecouvert() => limiteDecouvert;

 public bool setLimiteDecouvert(decimal valeur) {
     if (valeur < 0 || valeur > 2000m) {
         return false;
     }
     limiteDecouvert = valeur;
     return true;
 }
```

- **Utilisation externe (côté code appelant) :**
    
    ```C#
    CompteBancaire c = new CompteBancaire(123, "Alice", 500);
    int num = c.getNumero(); // Appel d'une méthode
    c.setLimiteDecouvert(800); // Appel d'une méthode avec validation
    ```
##  Limites pédagogiques

Cette syntaxe est directement héritée de langages comme Java ou C++. Bien qu'efficace, elle est **très verbeuse** en C# et ne profite pas des sucre-syntaxiques natifs du langage.
# Version 2 : L'introduction des Propriétés C# (Encapsulation native)

C# introduit ici un concept clé : **les propriétés** (`property`). On supprime les méthodes `getX()` et `setX()` au profit de blocs `get` et `set` attachés à un nom de propriété en PascalCase.

Les attributs privés sont toujours présents

Le syntaxe  de base d'une propriété est la suivante  :

```C#
public type NomPropriété {
    get {
        return nomAttribut;
    }
    set {
        nomAttribut = value;
    }
}
```

Si la propriété n'a besoin que d'un `get` (lecture seule), on peut utiliser l'écriture condensée (corps d'expression) :

Si la propriété est en lecture simple la clause set disparait mais il devient alors encore plus simple d'utiliser l'écriture condensé comme pour un attribut calculé

```C#
public type NomPropriété => nomAttribut
```
### Ce qui change par rapport à la V1

1. **Disparition des méthodes get/set :** Les méthodes `getNumero()` laissent place à la propriété en lecture seule `Numero`.

Pour une propriété en lecture seule 

```C#
public int Numero => numero;
```

Pour une propriété en lecture écriture avec contrôle

```C#
public static decimal TauxDecouvertAutorise {
     get => tauxDecouvertAutorise;
     set {
           if (value < 0 || value > 0.2m) {
               throw new ArgumentOutOfRangeException(nameof(value), "Le taux de découvert doit être compris entre 0 et 0.20.");
            }
            tauxDecouvertAutorise = value;
     }
}
```

```C#
public decimal LimiteDecouvert {
    get => limiteDecouvert;
    set {
        if (value < 0 || value > 2000) {
            throw new ArgumentOutOfRangeException(...);
        }
        limiteDecouvert = value;
    }
}
```


<div style="border: 1px solid #4a90e2; background-color: #eef6ff; padding: 12px; border-radius: 8px; color: #2874a6;">
<strong>À retenir</strong><br>
Les propriétés permettent de conserver les contrôles mis en place sur les accesseur de type 'set'<br>
Cependant une propriété ne peut pas renvoyer de valeur (impossible ici de renvoyer un booléen)  comme dans setTauxDecouvertAutorise et setLimiteDecouvert. 
<br>En cas de valeur erronée, une exception est maintenant levée
</div>

Les méthodes de gestion (méthodes métier), debiter, crediter, estADecouvert et ToString, ne subissent aucune modification
Le constructeur ne subit aucune modification/

2. **Accès syntaxique simplifié :** On manipule les propriétés comme si c'étaient des variables publiques, alors qu'elles exécutent du code en coulisses.
    
    - _Avant :_ `c.getNumero()`
    - _Après :_ `c.Numero`

Puisqu'un setter de propriété lance désormais une exception (ArgumentOutOfRangeException) en cas de valeur invalide (au lieu de retourner simplement false), le programme de test doit intégrer un bloc try-catch sur le changement du taux de découvert autorisé et sur la modification de la limite de découvert

```C#
try {
    // Utilisation de la propriété statique via une affectation directe
    CompteBancaire.TauxDecouvertAutorise = 0.25m;
    Console.WriteLine($"Nouveau taux de découvert appliqué : {CompteBancaire.TauxDecouvertAutorise:p0}");
} catch (ArgumentOutOfRangeException ex) {
    Console.WriteLine($"Modification du taux refusée : {ex.Message}");
}
```

# Version 3 : Les Propriétés Automatiques (Allègement du code)

Dans la version 2, on devait obligatoirement déclarer un attribut privé de soutien (appelé _backing field_) comme `private readonly int numero;` juste pour stocker la valeur de la propriété.

Le syntaxe  de base d'une propriété est la suivante  :

```C#
public type NomPropriété { get; set;}
```
### Ce qui change par rapport à la V2

- **Le compilateur fait le travail :** Pour les propriétés qui n'ont pas besoin de logique particulière (comme `Numero` ou `Titulaire`), on utilise la syntaxe des **propriétés automatiques** :
       
    ```C#
    public int Numero { get; }
    public string Titulaire { get; }
    ```

Pour le moment on conserve dans l'état les propriétés qui nécessite un contrôle, nous verrons plus tard une solution pour les convertir aussi en propriété automatique

- **Gain de lisibilité :** Plus besoin de déclarer des champs privés inutiles pour ces données. Le compilateur génère automatiquement le stockage en arrière-plan.
# Version 4 : L'initialiseur d'objets, `required` et `init` (Modernité C#)

La dernière version modernise la création des objets pour permettre l'utilisation de la syntaxe par **initialiseur d'objets** (les accolades `{ }` lors du `new`), tout en garantissant la sécurité des données.

###  Les nouveautés majeures

1. **L'accesseur `init` (Immutabilité après création) :** Les propriétés `Numero` et `Titulaire` utilisent désormais `{ get; init; }`. Cela signifie qu'on peut leur assigner une valeur _uniquement_ lors de la création de l'objet, après quoi elles deviennent en lecture seule (sécurité maximale).
    
2. **Le mot-clé `required` :** Rend obligatoires les propriétés `Numero` et `Titulaire` lors de l'instanciation. Le compilateur refusera de compiler si l'on oublie de les renseigner.
    
3. **Le constructeur par défaut et l'attribut `[SetsRequiredMembers]` :**
    
    - Grâce à `required`, un constructeur vide `public CompteBancaire() { }` redevient possible.
        
    - Le constructeur classique est annoté de `[SetsRequiredMembers]` pour rassurer le compilateur en lui indiquant que ce constructeur initialise bien toutes les propriétés requises.
        
4. **Syntaxe de l'initialiseur d'objets (Côté code client) :** Grâce à cette version, on peut instancier un compte de manière très lisible et flexible :
    
    ```C#
    CompteBancaire c = new CompteBancaire {
        Numero = 456,
        Titulaire = "Bob",
        LimiteDecouvert = 1000
    };
    ```
    
# Modification des version afin d'éviter la faille sur la limite du découvert

Vous avez remarqué qu'il était possible de contourner la limite des 2000 euros de découvert autorisé car le constructeur alimente la limite de découvert sans passer par la méthode ou l'accesseur selon la version.

```C#
    compteB = new CompteBancaire(2, "Bob Martin", 20000);
```

Pour pallier cette faille plusieurs solutions sont possibles

La première consiste à intégrer le contrôle dans le constructeur

Nous choisissons ici de supprimer l'initialisation de la limite dans le constructeur afin d'en faire une méthode métier : definirLimiteDecouvert

Nous choissions de passer à une modèle utilisant uniquement des propriétés automatiques et de transférer les contrôles de valeur pour la limite de découvert et  la taux de découvert dans des méthodes métiers de type booléen

La classe finale
```C#
public class CompteBancaire {
    // Propriétés automatiques

    public static decimal TauxDecouvertAutorise { get; private set; } = 0.1m;

    public decimal LimiteDecouvert { get; private set; }

    public required int Numero { get; init; }
    public required string Titulaire { get; init; }

    public decimal Solde { get; private set; } = 0;


    // Propriété calculée pour le solde disponible (Solde + Limite)
    public decimal SoldeDisponible => Solde + LimiteDecouvert;


    // Constructeur par défaut pour permettre l'initialisation des propriétés obligatoires (required)
    public CompteBancaire() { }

    // Constructeur n'initialisant que les propriétés obligatoires (required) 
    [SetsRequiredMembers]
    public CompteBancaire(int numero, string titulaire ) {
        Numero = numero;
        Titulaire = titulaire;
    }


    // Méthodes de gestion du compte bancaire 

    public static bool changerTauxDecouvertAutorise(decimal nouveauTaux) {
        if (nouveauTaux < 0 || nouveauTaux > 0.2m) {
            return false;
        }
        TauxDecouvertAutorise = nouveauTaux;
        return true;
    }

    public bool changerLimiteDecouvert(decimal nouvelleLimite) {
        if (nouvelleLimite < 0 || nouvelleLimite > 2000) {
            return false;
        }
        LimiteDecouvert = nouvelleLimite;
        return true;
    }

    public bool crediter(decimal montant) {
        if (montant <= 0) {
            return false;
        }
        Solde += montant;
        return true;
    }

    public bool debiter(decimal montant) {
        if (montant <= 0 || SoldeDisponible < montant) {
            return false;
        }
        Solde -= montant;
        return true;
    }

    public bool estADecouvert() => Solde < 0;

    // Redéfinition de la méthode ToString
    public override string ToString() {
        return $"\tNuméro              : {Numero}\n" +
               $"\tTitulaire           : {Titulaire}\n" +
               $"\tSolde réel          : {Solde:n}\n" +
               $"\tLimite de découvert : {LimiteDecouvert:n}\n" +
               $"\tSolde disponible    : {SoldeDisponible:n}\n";
    }
}
```

Adaptation du programme de test : plus besoin de try catch

Extrait 

```C#
CompteBancaire compteB = new CompteBancaire(2, "Bob Martin");
if (!compteB.changerLimiteDecouvert(200)) {
    Console.WriteLine("Erreur lors de la modification de la limite de découvert du compte B");
}

if (CompteBancaire.changerTauxDecouvertAutorise(0.15m)) {
    Console.WriteLine($"Nouveau taux de découvert appliqué : {CompteBancaire.TauxDecouvertAutorise:p0}");
} else {
    Console.WriteLine("Modification du taux refusée : valeur hors limites (0 à 0.2)");
}

if (compteB.changerLimiteDecouvert(3000)) {
    Console.WriteLine("Nouvelle limite de découvert appliquée avec succès");
} else {
    Console.WriteLine("Modification de la limite refusée : valeur hors limites (0 à 2000)");
}
Console.WriteLine(compteB);
```
#  Tableau de synthèse pour les étudiants

| Version | Syntaxe d'accès aux données                            | Déclaration des champs                                                                 | Style / Époque                               |
| ------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------- | -------------------------------------------- |
| **V1**  | `c.getNumero()` / `c.setLimiteDecouvert(v)`            | Attributs privés explicites partout                                                    | Style procédural / Java                      |
| **V2**  | `c.Numero` / `c.LimiteDecouvert = v`                   | Attributs de soutien + Blocs `get`/`set`                                               | Premiers pas avec les propriétés C#          |
| **V3**  | `c.Numero` / `c.LimiteDecouvert = v`                   | Propriétés automatiques pour les simples, champs pour les autres                       | Code C# épuré et standard                    |
| **V4**  | `new() { Numero = ..., Titulaire = ... }`              | Propriétés `init` et `required`                                                        | C# Moderne (Init-only & Object Initializers) |
| **V5**  | c.LimiteDecouvert; if(c.changerLimiteDecourvert(300))  | Uniquement des propriétés automatiques avec contrôles sous la forme de méthodes métier |                                              |
