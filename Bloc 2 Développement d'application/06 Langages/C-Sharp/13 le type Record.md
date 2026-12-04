## 1. Présentation 

Un `record` est un type C# conçu pour représenter des objets orientés données, avec une approche centrée sur l'**immuabilité** et l'**égalité par valeur**. Contrairement à une `class` classique, le compilateur génère automatiquement plusieurs membres standards (`Equals`, `GetHashCode`, opérateurs `==` / `!=`, `ToString`, déconstructeur et prise en charge de l'expression `with`).
### Caractéristiques principales

- **Immuabilité par défaut :** Les propriétés issues des paramètres d'un constructeur primaire utilisent l'accesseur `init` : elles sont assignées à l'initialisation, puis verrouillées contre toute modification ultérieure. Il reste possible d'utiliser `set` sur une propriété si un champ doit rester modifiable.
    
- **Égalité par valeur :** Deux instances de `record` sont considérées égales si leurs propriétés participant à l'égalité ont des valeurs égales (et non pas uniquement parce qu'elles pointent vers la même adresse mémoire).

```C#
Commune c1 = new(1, "Amiens", 15.5m);
Commune c2 = new(1, "Amiens", 15.5m);

Console.WriteLine(c1 == c2); // True
```

- **Syntaxe concise :** Un `record` positionnel déclare ses propriétés directement dans sa signature, ce qui réduit le code répétitif.
    
- **Héritage :** Un `record` peut hériter d'un autre `record` (et un `record struct` peut implémenter des interfaces, bien que l'héritage de classe soit réservé aux types référence).
    

## 2. Différences clés : `class` vs `record`

|**Critère**|**class**|**record (record class)**|
|---|---|---|
|**Constructeur primaire**|Oui (depuis C# 12)|Oui|
|**Propriétés publiques auto-générées depuis le constructeur primaire**|Non (le paramètre reste un paramètre/champ sauf déclaration explicite)|Oui (généralement en `init`)|
|**Égalité par défaut**|Par référence|Par valeur|
|**Méthode `ToString()` générée**|Non (`Object.ToString()` par défaut)|Oui (affiche le type et les propriétés publiques)|
|**Expression `with`**|Non|Oui|
|**Mutabilité**|Mutable ou immuable selon la conception|Immuable par défaut, modifiable si `set` est utilisé|
### Constructeurs et initialiseur d'objet `{ }`

- **Constructeur généré :** Un `record` positionnel génère un constructeur acceptant les paramètres déclarés dans sa signature, mais **pas** de constructeur sans paramètre par défaut.
    
- **Classe classique :** Si aucun constructeur n'est écrit, un constructeur sans paramètre est généré. Dès qu'un constructeur est déclaré, ce constructeur sans paramètre disparaît sauf s'il est ajouté explicitement.
    
- **Syntaxe `new() { ... }` :** Pour utiliser l'initialiseur d'objet `{ ... }` sans passer d'arguments positionnels sur un `record` positionnel, il faut déclarer explicitement un constructeur sans paramètre (à utiliser avec prudence afin d'éviter des objets incomplets ou dans un état invalide).

```C#
public record CommuneAvecInit(int Id, string Nom, decimal Classement)
{
    // Permet l'initialisation via new() { Id = 1, Nom = "Amiens", Classement = 15.5m }
    public CommuneAvecInit() : this(0, string.Empty, 0m) { }
}
```
## 3. Cas d'utilisation

Les `record` conviennent particulièrement lorsque l'objet sert avant tout à transporter ou représenter des données cohérentes et stables :

- **DTO / réponses d'API :** Données reçues ou échangées dont l'intégrité ne doit pas être altérée en cours de traitement.
    
- **Configuration :** Paramètres ou options structurés.
    
- **Clés de collections (`Dictionary`, `HashSet`, `Distinct`) :** L'égalité par valeur et `GetHashCode()` facilitent la comparaison et la déduplication.
    
- **Événements et journaux (logs) :** Traces d'un fait passé qui ne doivent pas être réécrites.
    
- **Transactions ou relevés :** Données ponctuelles dont la valeur historique doit rester fidèle.

## 4. Exemples : `class` vs `record`

### Classe avec constructeur primaire (C# 12+)

```C#
public class CommuneClasse(int id, string nom, decimal classement)
{
    public int Id { get; } = id;
    public string Nom { get; } = nom;
    public decimal Classement { get; set; } = classement;
}
```

### `record` positionnel immuable

```C#
public record Commune(int Id, string Nom, decimal Classement);
```

Ici, `Id`, `Nom` et `Classement` sont générés automatiquement en lecture/initialisation (`init`).

### `record` avec une propriété modifiable (`set`)

```C#
public record CommuneModifiable(int Id, string Nom, decimal Classement)
{
    public decimal Classement { get; set; } = Classement;
}
```

Redéclarer `Classement` avec `set` autorise la modification de cette propriété après la création de l'instance.

## 5. Modifier une donnée avec l'expression `with`

L'expression `with` crée une **nouvelle instance** en copiant les valeurs existantes et en remplaçant uniquement les propriétés spécifiées. L'instance d'origine reste intacte.

```C#
public record Etudiant(string Nom, string Prenom, string Option, int Promotion) : IComparable<Etudiant>
{
    public Etudiant ChangerOption()
    {
        string nouvelleOption = Option == "SLAM" ? "SISR" : "SLAM";
        return this with { Option = nouvelleOption };
    }

    public override string ToString() => $"{Nom,-25} {Prenom,-25} {Option,-10} {Promotion,4}";

    public int CompareTo(Etudiant? other)
    {
        if (other is null) return 1;
        int cmpNom = string.Compare(Nom, other.Nom, StringComparison.OrdinalIgnoreCase);
        if (cmpNom != 0) return cmpNom;
        return string.Compare(Prenom, other.Prenom, StringComparison.OrdinalIgnoreCase);
    }
}
```

### Remplacer un élément dans une `List<Etudiant>`

Pour mettre à jour un élément d'une liste sans muter l'objet précédent, on génère la nouvelle instance avec `with` puis on la réaffecte à l'index souhaité :

```C#
Etudiant courant = lesEtudiants[index];
string nouvelleOption = courant.Option == "SLAM" ? "SISR" : "SLAM";
lesEtudiants[index] = courant with { Option = nouvelleOption };
```

- **Effet sur la liste :** L'élément à `index` pointe désormais vers le nouvel `Etudiant`.
    
- **Effet en mémoire :** L'ancienne instance existe toujours tant qu'une référence y pointe ; lorsqu'elle n'est plus référencée, elle devient éligible au _Garbage Collector_.