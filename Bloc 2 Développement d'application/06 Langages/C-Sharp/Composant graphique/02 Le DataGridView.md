## 1. Présentation

Le composant `System.Windows.Forms.DataGridView` affiche et gère des données tabulaires organisées en lignes (`DataGridViewRow`) et en colonnes (`DataGridViewColumn`), avec accès cellule par cellule (`DataGridViewCell`).

- **Indexation :** les index de lignes et de colonnes commencent à `0`.
- **Accès à la valeur d'une cellule :** plusieurs syntaxes permettent de lire ou modifier `Value` :

```C#
object val1 = dgvA[numColonne, numLigne].Value;
object val2 = dgv.Rows[numLigne].Cells[numColonne].Value;
object val3 = dgv.Rows[numLigne].Cells["nomColonne"].Value;
```

> **Attention à l'ordre des index :** l'indexeur direct `dgv[colIndex, rowIndex]` prend **la colonne en premier et la ligne en second**, alors que `dgv.Rows[rowIndex].Cells[colIndex]` prend **la ligne en premier et la colonne en second**.

## 2. Types de colonnes dans un `DataGridView`

|**Type de colonne**|**Rôle principal**|
|---|---|
|`DataGridViewTextBoxColumn`|Affiche ou édite du texte ; `ReadOnly` contrôle la modification.|
|`DataGridViewComboBoxColumn`|Permet de choisir une valeur dans une liste déroulante (`Items` ou `DataSource` / `DisplayMember` / `ValueMember`).|
|`DataGridViewCheckBoxColumn`|Affiche et édite des valeurs booléennes (`true` / `false` / `null` selon `ThreeState`).|
|`DataGridViewButtonColumn`|Affiche un bouton cliquable dans chaque cellule de la colonne.|
|`DataGridViewImageColumn`|Affiche des icônes ou images (`Image` ou icône/bitmap).|
|`DataGridViewLinkColumn`|Affiche des liens cliquables (`LinkText` / `UseColumnTextForLinkValue`).|

## 3. Gestion des colonnes (`dgv.Columns`)

|**Membre**|**Type**|**Rôle**|
|---|---|---|
|`Columns.Add(...)`|`int` / `DataGridViewColumn`|Ajoute une colonne (par type, texte d'en-tête ou instance de `DataGridViewColumn`).|
|`Columns.Insert(index, col)`|`void`|Insère une colonne existante à la position `index`.|
|`Columns.Remove("nomCol")`|`void`|Supprime la colonne portant le `Name` indiqué.|
|`Columns.RemoveAt(index)`|`void`|Supprime la colonne située à l'index `index`.|
|`Columns.Clear()`|`void`|Supprime toutes les colonnes (et les lignes associées).|
|`Columns["nomCol"]` / `Columns[i]`|`DataGridViewColumn`|Accède à une colonne par son nom (`Name`) ou son index.|
|`Columns.Count`|`int`|Retourne le nombre de colonnes.|
|`ColumnCount` _(sur `dgv`)_|`int`|Définit ou lit le nombre de colonnes (crée des `DataGridViewTextBoxColumn` par défaut, à configurer ensuite).|
## 4. Propriétés applicables sur une colonne

|**Propriété**|**Rôle**|**Valeurs / Usage courant**|
|---|---|---|
|`Name`|Identifiant de la colonne dans le code (`Columns["Nom"]`, `Cells["Nom"]`).|Ex. : `col.Name = "Nom";`|
|`HeaderText`|Texte affiché dans l'en-tête de colonne.|Ex. : `col.HeaderText = "Nom du produit";`|
|`Width`|Largeur de la colonne en pixels.|Ex. : `col.Width = 150;`|
|`Visible`|Affiche ou masque la colonne.|`true` ou `false`.|
|`SortMode`|Comportement de tri de la colonne.|`NotSortable`, `Automatic`, `Programmatic`.|
|`DefaultCellStyle`|Style par défaut des cellules de la colonne (police, couleurs, alignement, retour à la ligne).|Ex. : `col.DefaultCellStyle.BackColor = Color.LightBlue;`|
|`Frozen`|Fige la colonne lors du défilement horizontal.|`true` ou `false`.|
|`ReadOnly`|Interdit ou autorise la modification directe des cellules de la colonne.|`true` ou `false`.|
|`AutoSizeMode`|Mode de calcul automatique de la largeur.|`None`, `AllCells`, `DisplayedCells`, `Fill`, `DisplayedCellsExceptHeader`.|
### Exemples de création de colonnes

#### Colonne texte (`DataGridViewTextBoxColumn`)

```C#
DataGridViewTextBoxColumn col0 = new DataGridViewTextBoxColumn
{
    Name = "Nom",
    HeaderText = "Nom de l'étudiant",
    Width = 150,
    ReadOnly = true,
    Frozen = true,
    AutoSizeMode = DataGridViewAutoSizeColumnMode.Fill
};
col0.DefaultCellStyle.BackColor = Color.LightGray;
col0.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleLeft;

dgv.Columns.Add(col0);
```

#### Colonne liste déroulante (`DataGridViewComboBoxColumn`)

```C#
DataGridViewComboBoxColumn colCbx = new DataGridViewComboBoxColumn
{
    Name = "Option",
    HeaderText = "Option",
    DisplayStyle = DataGridViewComboBoxDisplayStyle.ComboBox
};
colCbx.Items.AddRange("SLAM", "SISR");
dgv.Columns.Add(colCbx);
```

_(Vous pouvez également alimenter `colCbx` via `DataSource`, `DisplayMember` et `ValueMember`.)_

#### Colonne case à cocher (`DataGridViewCheckBoxColumn`)

```C#
DataGridViewCheckBoxColumn colChk = new DataGridViewCheckBoxColumn
{
    Name = "Conduit",
    HeaderText = "Conduit",
    Width = 100,
    ReadOnly = true,
    FillWeight = 10
};
dgv.Columns.Add(colChk);
```

#### Colonne bouton (`DataGridViewButtonColumn`)

```C#
DataGridViewButtonColumn colBtn = new DataGridViewButtonColumn
{
    Name = "Action",
    HeaderText = "Action",
    Text = "Modifier",
    UseColumnTextForButtonValue = true
};
dgv.Columns.Add(colBtn);
```

#### Colonne image (`DataGridViewImageColumn`)

```C#
DataGridViewImageColumn colImg = new DataGridViewImageColumn
{
    Name = "Supprimer",
    HeaderText = "Supprimer",
    Image = Image.FromFile("supprimer.png") // ou Properties.Resources.supprimer
};
dgv.Columns.Add(colImg);
```

## 5. Gestion des lignes et sélection (`dgv.Rows` et `dgv`)

|**Membre**|**Type**|**Rôle**|
|---|---|---|
|`Rows.Add(...)`|`int`|Ajoute une ligne (vide ou pré-remplie) et retourne son index.|
|`Rows.Insert(index, row)`|`void`|Insère une `DataGridViewRow` à la position `index`.|
|`Rows.Remove(row)`|`void`|Supprime l'objet `DataGridViewRow` indiqué.|
|`Rows.RemoveAt(index)`|`void`|Supprime la ligne à l'index `index`.|
|`Rows.Clear()`|`void`|Supprime toutes les lignes.|
|`Rows[n].Selected`|`bool`|Sélectionne ou désélectionne la ligne `n`.|
|`SelectedRows`|`DataGridViewSelectedRowCollection`|Retourne les lignes actuellement sélectionnées (`SelectedRows[0]` pour la première).|
|`CurrentRow.Index`|`int`|Retourne l'index de la ligne courante _(vérifier `CurrentRow != null` avant d'accéder à `.Index`)_.|
|`RowCount`|`int`|Retourne le nombre de lignes.|
|`DataSource`|`object`|Lie le `DataGridView` à une source de données (liste, `BindingList<T>`, `DataTable`, etc.).|
|`HitTest(x, y)`|`HitTestInfo`|Identifie l'élément sous les coordonnées `(x, y)` (ligne, colonne, type de zone).|
|`Sort(col, direction)`|`void`|Trie selon une colonne (`System.ComponentModel.ListSortDirection.Ascending` / `Descending`).|

### Tri sur plusieurs colonnes avant remplissage

Pour trier sur plusieurs critères (par exemple `Nom` puis `Prenom`), triez la collection en amont avec LINQ (`OrderBy` / `ThenBy`) avant d'alimenter la grille :

```C#
var stagiairesTries = laSession.LesParticipants
    .OrderBy(s => s.Nom)
    .ThenBy(s => s.Prenom)
    .ToList();

dgvParticipants.Rows.Clear();
foreach (Stagiaire s in stagiairesTries)
{
    int i = dgvParticipants.Rows.Add();
    dgvParticipants.Rows[i].Cells["Id"].Value = s.Id;
    dgvParticipants.Rows[i].Cells["Nom"].Value = s.Nom;
    dgvParticipants.Rows[i].Cells["Prenom"].Value = s.Prenom;
}
```

## 6. Alimentation d'un `DataGridView`

### 6.1. Liaison par `DataSource`

Les objets de la collection doivent exposer des propriétés publiques pour générer automatiquement les colonnes (sauf si `AutoGenerateColumns = false` et que les colonnes sont définies à la main avec `DataPropertyName`).

```C#
dgv.DataSource = lesEtudiants;
```

Si la liste sous-jacente change et que vous n'utilisez pas une `BindingList<T>`, réaffectez `DataSource` (en passant par `null` plutôt que `""`) :

```C#
dgv.DataSource = null;
dgv.DataSource = lesEtudiants;
```

### 6.2. Alimentation ligne par ligne (`Rows.Add`)

Utilisez `SuspendLayout()` et `ResumeLayout()` lors d'ajouts multiples pour éviter des repeints inutiles :

```C#
dgvParticipants.SuspendLayout();
dgvParticipants.Rows.Clear();

foreach (Stagiaire s in laSession.LesParticipants)
{
    dgvParticipants.Rows.Add(s.Id, s.Nom, s.Prenom, s.LeClient.Nom, s);
}

dgvParticipants.ResumeLayout();
```

Vous pouvez aussi créer une ligne vide puis renseigner chaque cellule :

```C#
int i = dgvParticipants.Rows.Add();
dgvParticipants.Rows[i].Cells["Id"].Value = unStagiaire.Id;
dgvParticipants.Rows[i].Cells["Nom"].Value = unStagiaire.Nom;
```

## 7. Parcourir les lignes d'un `DataGridView`

En mode non lié (`Rows.Add`), pensez à ignorer `uneLigne.IsNewRow` si `AllowUserToAddRows` est activé :

```C#
foreach (DataGridViewRow uneLigne in dgv.Rows)
{
    if (uneLigne.IsNewRow) continue;

    if (uneLigne.Cells[0].Value is MaClasse objet)
    {
        // Exploiter objet
    }
}
```

## 8.Modèle à suivre pour configurer un DataGridView

Cette solution amène une fore redondance, mais c'est la plus rapide à mettre en oeuvre  si on accepte une certaines redondances.
C'est en quelque sorte un template à compléter soi-même.


```C#
pprivate void parametrerDgv(DataGridView unDgv) {
    if (unDgv == null) throw new ArgumentNullException(nameof(unDgv));

    #region paramètrage concernant le datagridview dans son ensemble

    // Largeur : à contrôler avec la largeur des colonnes si elle est définie
    // unDgv.Width = 700;

    // style de bordure
    unDgv.BorderStyle = BorderStyle.FixedSingle;

    // couleur de fond 
    unDgv.BackgroundColor = Color.White;

    // couleur de texte  
    unDgv.ForeColor = Color.Black;

    // police de caractères par défaut
    unDgv.DefaultCellStyle.Font = new Font("Georgia", 10);

    // mode de sélection dans le composant : FullRowSelect, CellSelect ...
    unDgv.SelectionMode = DataGridViewSelectionMode.FullRowSelect;

    // sélection multiple 
    unDgv.MultiSelect = false;

    // l'utilisateur peut-il ajouter ou supprimer des lignes ?
    unDgv.AllowUserToDeleteRows = false;
    unDgv.AllowUserToAddRows = false;

    // L'utilisateur peut-il modifier le contenu des cellules ou est-elle réservée à la programmation ?
    unDgv.EditMode = DataGridViewEditMode.EditProgrammatically;

    // l'utilisateur peut-il redimensionner les colonnes et les lignes ?
    unDgv.AllowUserToResizeColumns = false;
    unDgv.AllowUserToResizeRows = false;

    // l'utilisateur peut-il modifier l'ordre des colonnes ?
    unDgv.AllowUserToOrderColumns = false;

    // le composant accepte t'il le 'déposer' dans un Glisser - Déposer ?
    unDgv.AllowDrop = false;

    // Dimensionner la hauteur du DataGridview en fonction du nombre de lignes
    // unDgv.Height = monPanier.NbArticle * (unDgv.RowTemplate.Height) + unDgv.ColumnHeadersHeight;

    #endregion

    #region paramètrage concernant la ligne d'entête (les entêtes de chaque colonnes)

    // visibilité
    unDgv.ColumnHeadersVisible = true;

    // bordure
    unDgv.ColumnHeadersBorderStyle = DataGridViewHeaderBorderStyle.Single;

    // style  [à adapter] (ici : noir sur fond transparent sans mise en évidence de la sélection)
    unDgv.EnableHeadersVisualStyles = false;
    DataGridViewCellStyle style = unDgv.ColumnHeadersDefaultCellStyle;
    style.BackColor = Color.WhiteSmoke;
    style.ForeColor = Color.Black;
    style.SelectionBackColor = Color.WhiteSmoke;    // même couleur que backColor pour ne pas mettre en évidence la colonne sélectionnée
    style.SelectionForeColor = Color.Black;
    style.Alignment = DataGridViewContentAlignment.MiddleCenter;
    style.Font = new Font("Georgia", 10, FontStyle.Bold);

    // hauteur 
    unDgv.ColumnHeadersHeightSizeMode = DataGridViewColumnHeadersHeightSizeMode.EnableResizing;
    unDgv.ColumnHeadersHeight = 40;

    #endregion

    #region paramètrage concernant l'entête de ligne (la colonne d'entête ou le sélecteur)

    // visible 
    unDgv.RowHeadersVisible = false;

    // style de bordure  
    unDgv.RowHeadersBorderStyle = DataGridViewHeaderBorderStyle.None;

    #endregion

    #region paramètrage au niveau des lignes

    // Hauteur 
    unDgv.RowTemplate.Height = 30;

    #endregion

    #region paramètrage au niveau des cellules

    // style de bordure 
    unDgv.CellBorderStyle = DataGridViewCellBorderStyle.Single;

    // couleur de fond, ne pas utiliser transparent car la couleur de la ligne sélectionnée restera après sélection
    unDgv.RowsDefaultCellStyle.BackColor = Color.White;

    // Couleur alternative appliquée une ligne sur deux
    unDgv.AlternatingRowsDefaultCellStyle.BackColor = Color.FromArgb(255, 238, 238, 238);

    #endregion

    #region paramètrage au niveau de la zone sélectionnée

    // couleur de fond mettre la même que les cellules si on ne veut pas mettre la zone en évidence 
    unDgv.RowsDefaultCellStyle.SelectionBackColor = System.Drawing.Color.Lavender;

    // couleur du texte
    unDgv.RowsDefaultCellStyle.SelectionForeColor = System.Drawing.Color.Black;

    #endregion

    #region paramètrage des colonnes

    unDgv.Columns.Clear();

    // faut-il ajuster automatiquement la taille des colonnes à leur contenu (commenter la ligne si non)
    // unDgv.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.AllCells;

    // faut-il ajuster automatiquement la taille des colonnes par un ajustement proportionnel à la largeur totale (commenter la ligne si non)
    // On désactive le mode global Fill pour ne l'appliquer qu'à la colonne Désignation
    unDgv.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.None;

    // description de chaque colonne  [partie à personnaliser] : visibilité, largeur, alignement cellule et entête si ellene correspond pas à la valeur par défaut
    DataGridViewTextBoxColumn colReference = new DataGridViewTextBoxColumn();
    colReference.Name = "Reference";
    colReference.HeaderText = "Référence";
    colReference.Width = 120;
    colReference.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleCenter;
    unDgv.Columns.Add(colReference);

    DataGridViewTextBoxColumn colDesignation = new DataGridViewTextBoxColumn();
    colDesignation.Name = "Designation";
    colDesignation.HeaderText = "Désignation";
    colDesignation.MinimumWidth = 200; // largeur minimale garantie même sur petit écran
    colDesignation.AutoSizeMode = DataGridViewAutoSizeColumnMode.Fill; // seule colonne qui s'adapte à la largeur disponible
                                                                       // alignement à gauche uniqument pour la colonne Désignation
    colDesignation.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleLeft;
    colDesignation.HeaderCell.Style.Alignment = DataGridViewContentAlignment.MiddleLeft;
    unDgv.Columns.Add(colDesignation);

    DataGridViewTextBoxColumn colPrixTtc = new DataGridViewTextBoxColumn();
    colPrixTtc.Name = "PrixTtc";
    colPrixTtc.HeaderText = "Prix TTC";
    colPrixTtc.Width = 100;
    colPrixTtc.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
    colPrixTtc.DefaultCellStyle.Format = "C2"; // format monétaire (ex. 12,50 €)
    unDgv.Columns.Add(colPrixTtc);

    DataGridViewTextBoxColumn colQuantite = new DataGridViewTextBoxColumn();
    colQuantite.Name = "Quantite";
    colQuantite.HeaderText = "Quantité";
    colQuantite.Width = 80;
    colQuantite.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleCenter;
    unDgv.Columns.Add(colQuantite);

    DataGridViewTextBoxColumn colMasquee = new DataGridViewTextBoxColumn();
    colMasquee.Name = "Objet";
    colMasquee.HeaderText = "Objet";
    colMasquee.Visible = false;
    unDgv.Columns.Add(colMasquee);

    // ajout d'une colonne contenant le bouton supprimer
    DataGridViewButtonColumn uneColonneBouton = new DataGridViewButtonColumn();
    uneColonneBouton.HeaderText = "Action";
    uneColonneBouton.Name = "Action";
    uneColonneBouton.Text = "Supprimer";
    uneColonneBouton.Width = 100;
    uneColonneBouton.UseColumnTextForButtonValue = true;
    unDgv.Columns.Add(uneColonneBouton);

    // faut-il désactiver le tri sur toutes les colonnes ? (commenter les lignes si non)
    for (int i = 0; i < unDgv.ColumnCount; i++)
        unDgv.Columns[i].SortMode = DataGridViewColumnSortMode.NotSortable;

    #endregion
}
```

> **Note :** évitez `dgv.Enabled = false` pour bloquer l'édition : cela désactive aussi le défilement et la sélection. Préférez `ReadOnly = true`, `EditMode = DataGridViewEditMode.EditProgrammatically` ou `SelectionMode = DataGridViewSelectionMode.FullRowSelect`.

## 9. Opérations courantes

### Retour à la ligne automatique dans une colonne

```C#
dgv.Columns[2].DefaultCellStyle.WrapMode = DataGridViewTriState.True;
dgv.AutoSizeRowsMode = DataGridViewAutoSizeRowsMode.AllCells;
```

### Masquer une colonne

```C#
dgv.Columns["Id"].Visible = false;
// ou : dgv.Columns[0].Visible = false;
```

### Supprimer la ligne sélectionnée en toute sécurité

```C#
if (dgv.CurrentRow != null && !dgv.CurrentRow.IsNewRow)
{
    dgv.Rows.RemoveAt(dgv.CurrentRow.Index);
}
```

### Colorer une ligne selon une condition

Utilisez l'opérateur d'égalité `==` (et non `=`, qui est une affectation), et appliquez le style aux cellules de la ligne :

```C#
foreach (DataGridViewRow row in dgv.Rows)
{
    if (row.IsNewRow) continue;

    bool estSlam = row.Cells["Option"].Value?.ToString() == "SLAM";
    Color couleurFond = estSlam ? Color.MistyRose : Color.White;

    foreach (DataGridViewCell cell in row.Cells)
    {
        cell.Style.BackColor = couleurFond;
    }
}
```

_(Si `SelectionMode = FullRowSelect`, la couleur `SelectionBackColor` reste affichée sur la ligne active tant qu'elle est sélectionnée.)_

### Ajuster la taille et centrer un `DataGridView` non ancré

```C#
int largeur = 0;
foreach (DataGridViewColumn colonne in dgv.Columns)
{
    if (colonne.Visible)
    {
        largeur += colonne.Width;
    }
}
dgv.Width = largeur + (dgv.RowHeadersVisible ? dgv.RowHeadersWidth : 0) + 2;

int hauteur = dgv.Rows.GetRowsHeight(DataGridViewElementStates.Visible)
            + (dgv.ColumnHeadersVisible ? dgv.ColumnHeadersHeight : 0)
            + 2;
dgv.Height = Math.Min(hauteur, 800);

// Centrer dans le formulaire parent
dgv.Left = Math.Max(0, (this.ClientSize.Width - dgv.Width) / 2);
dgv.Top = Math.Max(0, (this.ClientSize.Height - dgv.Height) / 2);
```

## 10. Principaux événements

### Clic sur une cellule (`CellClick` / `CellContentClick`)

Vérifiez toujours `e.RowIndex >= 0` afin d'ignorer les clics sur l'en-tête de colonne (`RowIndex == -1`) :

```C#
private void dgvA_CellClick(object sender, DataGridViewCellEventArgs e)
{
    if (e.RowIndex < 0 || e.ColumnIndex != 4) return;

    string id = dgvA.Rows[e.RowIndex].Cells[0].Value?.ToString() ?? string.Empty;
    string uneOption = dgvA.Rows[e.RowIndex].Cells[3].Value?.ToString() ?? string.Empty;

    ModifierOption(id, uneOption);
}
```

_(Pour un bouton ou lien, `CellContentClick` se déclenche spécifiquement lorsque l'utilisateur clique sur le contenu cliquable de la cellule.)_

### Changement de sélection (`SelectionChanged`)

Vérifiez qu'au moins une ligne est sélectionnée avant de lire `SelectedRows[0]` :

```C#
private void dgvPraticiens_SelectionChanged(object sender, EventArgs e)
{
    if (dgvPraticiens.SelectedRows.Count == 0) return;

    if (dgvPraticiens.SelectedRows[0].Cells[0].Value is Praticien praticien)
    {
        lePraticien = praticien;
        RemplirPraticien();
    }
}
```