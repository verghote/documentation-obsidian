## 1. Présentation

Le composant `System.Windows.Forms.ComboBox` combine une zone de texte (ou d'affichage) et une liste déroulante. Il permet à l'utilisateur de sélectionner un élément dans une liste et, selon le mode choisi, de saisir ou modifier librement du texte.

- **Types d'éléments :** la liste peut contenir tout type de données (`int`, `string`, `DateTime`, objets métier personnalisés).
    
- **Différence avec `ListBox` :** contrairement à une `ListBox` dont la liste reste visible en permanence, la liste d'un `ComboBox` se déplie à la demande (sauf en mode `ComboBoxStyle.Simple`).
    

## 2. Principaux membres

### Propriétés et méthodes clés

|**Membre**|**Type**|**Rôle**|
|---|---|---|
|`ResetText()`|`void`|Réinitialise la valeur par défaut de la propriété `Text`.|
|`SelectedIndex`|`int`|Obtient ou définit l'index (base 0) de l'élément sélectionné (`-1` si aucune sélection).|
|`SelectedItem`|`object`|Obtient ou définit l'objet actuellement sélectionné dans la liste.|
|`SelectedValue`|`object`|Obtient ou définit la valeur extraite de la propriété désignée par `ValueMember`.|
|`Text`|`string`|Obtient ou définit le texte affiché ou saisi dans le contrôle.|
|`DataSource`|`object`|Définit la source de données liée au contrôle (liste, tableau, `DataTable`, `BindingSource`, etc.).|
|`DisplayMember`|`string`|Nom de la propriété (ou colonne) utilisée pour afficher le texte de chaque élément.|
|`ValueMember`|`string`|Nom de la propriété (ou colonne) utilisée pour alimenter `SelectedValue`.|
|`DropDownStyle`|`ComboBoxStyle`|Contrôle l'apparence et la possibilité de saisie libre (`DropDown`, `DropDownList`, `Simple`).|
|`Sort()`|`void`|Trie les éléments de la collection `Items` (non compatible si `DataSource` est définie ; nécessite `IComparable` pour des objets).|

### Collection `Items` (alimentation manuelle)

|**Membre**|**Type**|**Rôle**|
|---|---|---|
|`Items`|`ObjectCollection`|Retourne la collection des éléments de la zone de liste.|
|`Items.Count`|`int`|Retourne le nombre d'éléments présents dans `Items`.|
|`Items.Add(element)`|`void`|Ajoute un élément à la fin de la liste.|
|`Items.AddRange(object[])`|`void`|Ajoute plusieurs éléments en une seule opération.|
|`Items.Contains(element)`|`bool`|Indique si l'élément figure dans la liste.|
|`Items.Remove(element)`|`void`|Supprime l'occurrence spécifiée de la liste.|
|`Items.RemoveAt(index)`|`void`|Supprime l'élément situé à l'index indiqué.|
|`Items.Clear()`|`void`|Vide entièrement la collection `Items`.|

## 3. Alimentation de la zone de liste ligne par ligne (`Items`)

### 3.1. Alimentation par valeurs simples



```C#
cbxA.Items.Clear();
cbxA.Items.Add(1);
cbxA.Items.Add(2);
cbxA.Items.Add(3);

// Aucune sélection par défaut
cbxA.SelectedIndex = -1;
cbxA.ResetText();

// Ou sélection du premier élément
// cbxA.SelectedIndex = 0;
```

### 3.2. Alimentation à l'aide d'un tableau d'objets



```C#
object[] lesLignes = new object[5];
for (int i = 0; i < 5; i++)
{
    lesLignes[i] = i;
}

cbxA.Items.Clear();
cbxA.Items.AddRange(lesLignes);
```

### 3.3. Alimentation à l'aide d'une collection d'objets

Lorsque vous alimentez `Items` avec des objets personnalisés, `ComboBox` utilise par défaut `ToString()` pour l'affichage. Surcharger `ToString()` dans la classe permet d'afficher un libellé lisible, tout en récupérant l'objet complet via `SelectedItem`.



```C#
cbxA.Items.Clear();
foreach (Classe c in liste)
{
    cbxA.Items.Add(c);
}

if (cbxA.Items.Count > 0)
{
    cbxA.SelectedIndex = 0;
}
```

## 4. Alimentation par liaison de données (`DataSource`)

La liaison via `DataSource` est adaptée aux collections typées (`List<T>`, `BindingList<T>`, etc.).



```C#
List<Element> lesElements = mesDonnees.GetLesElements();

cbxA.DataSource = lesElements;
cbxA.DisplayMember = "Libelle"; // Nom exact de la propriété publique à afficher
cbxA.ValueMember = "Id";      // Nom exact de la propriété publique pour SelectedValue
```

Exemple de classe modèle exposant des propriétés publiques :

```C#
public class Element
{
    private readonly string id;
    private readonly string libelle;

    public Element(string id, string libelle)
    {
        this.id = id;
        this.libelle = libelle;
    }

    public string Id => id;
    public string Libelle => libelle;

    public override string ToString() => libelle;
}
```

- **Récupération de l'objet plutôt que `SelectedValue` :** caster `cbxA.SelectedItem` en `Element` permet d'accéder directement à toutes ses propriétés et méthodes sans dépendre de `ValueMember`.

```C#
if (cbxA.SelectedItem is Element monElement)
{
    string id = monElement.Id;
    string libelle = monElement.Libelle;
}
```

- **Repli sur `ToString()` :** si `DisplayMember` n'est pas renseigné, Windows Forms s'appuie sur `ToString()`.
    
- **Partager une même collection entre deux `ComboBox` :** sans `BindingContext` distinct, deux `ComboBox` liés à la même liste partagent le même `CurrencyManager` et voient leur sélection synchronisée.

```C#
cbxA.DataSource = lesElements;
cbxB.BindingContext = new BindingContext();
cbxB.DataSource = lesElements;
```

- **Alimenter depuis un dictionnaire (`Dictionary<TKey, TValue>`) :** passer la collection `Values` (ou `ToList()`).

```C#
cbxA.DataSource = Globale.db.LesFamilles.Values.ToList();
```

- **Mise à jour lorsque `DataSource` est utilisé :** la collection `Items` est verrouillée en liaison de données (`Items.Add` / `Items.Clear` lèvent une exception). Pour rafraîchir l'affichage, réaffectez `DataSource` (ou utilisez une `BindingList<T>`).

```C#
cbxA.DataSource = null;
cbxA.DataSource = lesElements;
cbxA.DisplayMember = "Libelle";
cbxA.ValueMember = "Id";
```

## 5. Pièges courants lors de l'initialisation

L'affectation de `DataSource` ou la modification de `SelectedIndex` par code déclenchent `SelectedIndexChanged`. Si le gestionnaire exécute une logique métier (requête, filtrage, mise à jour d'un autre contrôle), cela peut provoquer des appels prématurés ou des effets de bord.

- **Privilégier `SelectionChangeCommitted`** pour réagir uniquement aux choix effectués par l'utilisateur dans l'interface.
    
- **Suspendre temporairement l'abonnement** si `SelectedIndexChanged` doit rester utilisé lors d'une mise à jour programmatique :

```C#
cbxA.SelectedIndexChanged -= cbxA_SelectedIndexChanged;
try
{
    cbxA.DataSource = null;
    cbxA.DataSource = lesElements;
    cbxA.DisplayMember = "Libelle";
    cbxA.ValueMember = "Id";
    cbxA.SelectedIndex = -1;
}
finally
{
    cbxA.SelectedIndexChanged += cbxA_SelectedIndexChanged;
}
```

## 6. Opérations courantes

|**Opération**|**Code C#**|
|---|---|
|Index sélectionné|`int idx = cbxA.SelectedIndex;`|
|Élément sélectionné (`object` / typé)|`Element unElt = cbxA.SelectedItem as Element;`|
|Propriété `Id` de l'élément sélectionné|`string id = (cbxA.SelectedItem as Element)?.Id;` _(ou `cbxA.SelectedValue` si `ValueMember = "Id"`)_|
|Propriété `Libelle` de l'élément sélectionné|`string lib = (cbxA.SelectedItem as Element)?.Libelle;`|
|Supprimer l'élément sélectionné (par objet)|`if (cbxA.SelectedItem != null) cbxA.Items.Remove(cbxA.SelectedItem);`|
|Supprimer l'élément sélectionné (par index)|`if (cbxA.SelectedIndex >= 0) cbxA.Items.RemoveAt(cbxA.SelectedIndex);`|
|Sélectionner par index ou par objet|`cbxA.SelectedIndex = n;` / `cbxA.SelectedItem = unElement;`|
|Aucune sélection|`cbxA.SelectedIndex = -1; cbxA.ResetText();`|

## 7. Contrôle de la saisie et validation

Par défaut (`ComboBoxStyle.DropDown`), l'utilisateur peut saisir n'importe quel texte libre ou effacer la zone de saisie.

- **Forcer la sélection dans la liste :** passer en mode `ComboBoxStyle.DropDownList` interdit la saisie libre et transforme le contrôle en liste déroulante stricte.

```C#
cbxMotif.DropDownStyle = ComboBoxStyle.DropDownList;
```

- **Champ facultatif ou saisie contrôlée :** si l'utilisateur n'est pas obligé de choisir une valeur (ou si vous devez vérifier l'état avant validation), contrôlez `SelectedItem` / `SelectedIndex` et `Text` lors de la validation du formulaire, puis affichez le retour d'erreur directement sur le formulaire (par exemple via un `ErrorProvider` ou un libellé dédié plutôt qu'une boîte modale répétitive).
    


# 8. Autocomplétion sur une `ComboBox`

Pour activer l'autocomplétion sur une `ComboBox`, on combine deux propriétés :

- **`AutoCompleteMode`** : définit le comportement de saisie (`Suggest`, `Append`, `SuggestAppend` pour suggérer dans une liste et compléter automatiquement le texte tapé, ou `None`).
    
- **`AutoCompleteSource`** : indique d'où proviennent les suggestions (`ListItems` pour utiliser les éléments de la `ComboBox`, `FileSystem`, `HistoryList`, etc.).


```C#
// Alimentation de la ComboBox des articles
cbxArticle.DataSource = lesArticles.Values.ToList();
cbxArticle.DisplayMember = "Designation";
cbxArticle.ValueMember = "Reference";
cbxArticle.SelectedIndex = 0;

// Mise en place de l'autocomplétion à partir des éléments de la liste
cbxArticle.AutoCompleteMode = AutoCompleteMode.SuggestAppend;
cbxArticle.AutoCompleteSource = AutoCompleteSource.ListItems;
```

> **Point d'attention :** l'autocomplétion nécessite que la zone de texte soit modifiable par l'utilisateur (`DropDownStyle = ComboBoxStyle.DropDown`, valeur par défaut). En mode `ComboBoxStyle.DropDownList`, la saisie libre étant bloquée, le comportement de saisie/complétion automatique est inopérant. De plus, définissez `AutoCompleteSource` et `AutoCompleteMode` _après_ avoir renseigné `DataSource` et `DisplayMember` afin que la liste de suggestions reflète bien la propriété affichée.

## 9. Principaux événements

|**Événement**|**Déclenchement**|**Usage typique**|
|---|---|---|
|`SelectedIndexChanged`|À chaque changement de `SelectedIndex` (utilisateur ou code).|Mettre à jour l'interface liée à la sélection courante (avec précaution lors du chargement).|
|`SelectionChangeCommitted`|Uniquement lorsque l'utilisateur valide un choix dans la liste déroulante.|Déclencher une action métier suite à une sélection manuelle de l'utilisateur.|
|`SelectedValueChanged`|Lorsque la valeur issue de `SelectedValue` change (utilisateur ou code).|Réagir au changement de valeur clé (identifiant, code) plutôt qu'à l'index.|
|`TextChanged`|À chaque modification de la propriété `Text` (saisie clavier ou code).|Valider ou filtrer une saisie textuelle en temps réel.|
|`DropDown`|Juste avant l'ouverture de la liste déroulante.|Charger dynamiquement ou actualiser les éléments avant affichage.|