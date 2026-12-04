
Dans une application Windows Forms, l'impression repose sur un système de dessin graphique : chaque page à imprimer est générée comme une surface graphique (`Graphics`) sur laquelle on trace du texte, des lignes, des formes ou des images.

# 1. Les composants essentiels

Pour mettre en place une chaîne d'impression complète, on utilise principalement **trois composants non visuels** (qui s'affichent dans la barre inférieure du concepteur Windows Forms) :

| Composant                | Rôle principal                                                                                                                      | Nommage recommandé                |
| :----------------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------- |
| **`PrintDocument`**      | Cœur du mécanisme d'impression. Il gère la configuration de la page et déclenche l'événement `PrintPage` pour dessiner chaque page. | `printDocument1` ou `printPanier` |
| **`PrintDialog`**        | Affiche la boîte de dialogue standard de Windows permettant à l'utilisateur de choisir son imprimante, le nombre de copies, etc.    | `choixImprimante`                 |
| **`PrintPreviewDialog`** | Affiche une fenêtre d'aperçu avant impression permettant de visualiser le rendu page par page avant d'imprimer.                     | `apercuPanier`                    |

## Déclenchement depuis l'interface utilisateur

Pour lancer l'impression, on utilise généralement un `Button` ou une `PictureBox` (pratique pour afficher une icône d'imprimante redimensionnable via `SizeMode = PictureBoxSizeMode.Zoom`).

## Cas A : Impression directe avec choix de l'imprimante
```csharp
private void imgImprimer_Click(object sender, EventArgs e)
{
    printPanier.DocumentName = "Panier";
    printPanier.DefaultPageSettings.Landscape = false; // Mode portrait (true pour paysage)

    // Liaison entre la boîte de dialogue et le document
    choixImprimante.Document = printPanier;

    if (choixImprimante.ShowDialog() == DialogResult.OK)
    {
        printPanier.Print(); // Déclenche l'événement PrintPage
    }
}
```

## Cas B : Passage par l'aperçu avant impression
```csharp
private void imgApercu_Click(object sender, EventArgs e)
{
    printPanier.DocumentName = "Panier";
    printPanier.DefaultPageSettings.Landscape = false;

    // Liaison entre la fenêtre d'aperçu et le document
    apercuPanier.Document = printPanier;
    apercuPanier.WindowState = FormWindowState.Maximized;

    // ShowDialog() déclenche automatiquement PrintPage pour générer l'aperçu
    apercuPanier.ShowDialog();
}
```

> **Astuce :** Si vous souhaitez d'abord choisir l'imprimante **puis** afficher l'aperçu correspondant à cette imprimante, affichez `choixImprimante.ShowDialog()` en premier, puis ouvrez `apercuPanier.ShowDialog()` si le résultat est `DialogResult.OK`.


# 2. L'événement `PrintPage` et les outils de dessin (`e.Graphics`)

L'appel à `Print()` (ou l'ouverture d'un `PrintPreviewDialog`) déclenche l'événement **`PrintPage`**.
Cette méthode est exécutée **une fois par page**.

```csharp
private void printPanier_PrintPage(object sender, System.Drawing.Printing.PrintPageEventArgs e)
{
    // Dessin de la page via e.Graphics
}
```

Le paramètre `e` (`PrintPageEventArgs`) fournit :
* **`e.Graphics`** : la surface de dessin représentant la page.
* **`e.MarginBounds`** : le rectangle délimitant la zone imprimable à l'intérieur des marges (`Top`, `Bottom`, `Left`, `Right`, `Width`, `Height`).
* **`e.PageBounds`** : les dimensions totales de la feuille physique.
* **`e.HasMorePages`** : booléen indiquant au système s'il doit rappeler `PrintPage` pour imprimer une page supplémentaire (`true`) ou arrêter l'impression (`false`).

## Les primitives graphiques principales

## 1. Préparer les styles (Polices, Pinceaux, Stylos)

> **Bonne pratique :** Les objets `Font`, `Pen` et `SolidBrush` consomment des ressources système (GDI+). Il est recommandé de les déclarer avec **`using`** pour les libérer automatiquement, ou d'utiliser les pinceaux prédéfinis (`Brushes.Black`, `Pens.Black`).

```csharp
using Font policeTitre = new Font("Courier New", 16, FontStyle.Bold);
using SolidBrush pinceauNoir = new SolidBrush(Color.Black); // ou simplement Brushes.Black
using Pen styloTrait = new Pen(Color.Black, 2); // Couleur et épaisseur en pixels
```

## 2. Dessiner une ligne (`DrawLine`)
```csharp
Point pointDepart = new Point(150, 100);
Point pointArrivee = new Point(600, 100);
e.Graphics.DrawLine(styloTrait, pointDepart, pointArrivee);
```

## 3. Dessiner un rectangle (`DrawRectangle`)
```csharp
// Surcharge 1 : avec un objet Rectangle (x, y, largeur, hauteur)
Rectangle zone = new Rectangle(100, 150, 400, 50);
e.Graphics.DrawRectangle(styloTrait, zone);

// Surcharge 2 : directement avec les coordonnées
e.Graphics.DrawRectangle(styloTrait, 100, 150, 400, 50);
```

## 4. Dessiner du texte simple (`DrawString`)
```csharp
PointF position = new PointF(100, 120);
e.Graphics.DrawString("Récapitulatif de commande", policeTitre, Brushes.Black, position);
```

## 5. Dessiner du texte aligné dans un cadre (`StringFormat`)
Pour centrer un texte ou l'aligner à droite (indispensable pour des montants ou des colonnes), on utilise un `RectangleF` combiné à un `StringFormat` :

```csharp
RectangleF cadre = new RectangleF(100, 150, 400, 50);

using StringFormat format = new StringFormat();
format.Alignment = StringAlignment.Center;      // Horizontal : Near (gauche), Center, Far (droite)
format.LineAlignment = StringAlignment.Center;  // Vertical   : Near (haut), Center, Far (bas)

e.Graphics.DrawString("Texte centré", policeTitre, Brushes.Black, cadre, format);
```

# 3. Impression d'un texte brut sur plusieurs pages (`MeasureString`)

Lorsqu'on souhaite imprimer un long bloc de texte sans mise en forme complexe, la méthode `MeasureString` calcule automatiquement combien de caractères tiennent dans la zone imprimable (`e.MarginBounds`).

```csharp
// Variable membre de la classe (initialisée AVANT de lancer Print())
private string texteAImprimer = "";

private void btnImprimerTexte_Click(object sender, EventArgs e)
{
    texteAImprimer = txtContenu.Text; // Initialisation ici, JAMAIS dans PrintPage !
    printTexte.Print();
}

private void printTexte_PrintPage(object sender, System.Drawing.Printing.PrintPageEventArgs e)
{
    // 1. Calcule le nombre de caractères et de lignes qui tiennent dans la page
    e.Graphics.MeasureString(
        texteAImprimer,
        this.Font,
        e.MarginBounds.Size,
        StringFormat.GenericTypographic,
        out int charactersOnPage,
        out int linesPerPage
    );

    // 2. Dessine la portion de texte correspondante sur la page actuelle
    e.Graphics.DrawString(
        texteAImprimer,
        this.Font,
        Brushes.Black,
        e.MarginBounds,
        StringFormat.GenericTypographic
    );

    // 3. Retire du texte restant ce qui vient d'être imprimé
    texteAImprimer = texteAImprimer.Substring(charactersOnPage);

    // 4. Demande une nouvelle page tant qu'il reste des caractères
    e.HasMorePages = (texteAImprimer.Length > 0);
}
```

> **Piège classique :** Ne réinitialisez jamais `texteAImprimer` à l'intérieur de `PrintPage`, sinon la chaîne ne se videra jamais et l'impression entrera dans une boucle infinie de pages.

# 4. Impression personnalisée multi-pages (Listes, Tableaux, Factures)

Lorsqu'on imprime une liste d'objets (articles d'un panier, lignes de facture), `PrintPage` est rappelée à chaque nouvelle page tant que `e.HasMorePages = true`.

## Pourquoi éviter la boucle `foreach` ?
Une boucle `foreach` recommence systématiquement au premier élément de la collection à chaque appel de `PrintPage` : toutes les pages afficheraient donc les mêmes premières lignes en boucle.

## La solution : un index global + une boucle `while` + gestion des marges
1. On conserve la position dans la liste grâce à un **index déclaré au niveau de la classe** (`private int indexElement = 0;`).
2. On réinitialise cet index à `0` dans l'événement **`BeginPrint`** (qui se déclenche une seule fois au début de chaque impression ou aperçu).
3. On surveille la coordonnée verticale `y` et on la compare à `e.MarginBounds.Bottom` pour déclencher le saut de page.

```csharp
private int indexElement = 0;

// Se déclenche automatiquement au début de chaque impression (et lors du clic sur Imprimer dans l'aperçu)
private void printElt_BeginPrint(object sender, System.Drawing.Printing.PrintEventArgs e)
{
    indexElement = 0;
}

private void printElt_PrintPage(object sender, System.Drawing.Printing.PrintPageEventArgs e)
{
    // Par défaut, on considère qu'il n'y aura pas de page suivante
    e.HasMorePages = false;

    int x = e.MarginBounds.Left;
    int y = e.MarginBounds.Top;
    int hauteurLigne = 25;

    // Dessin éventuel de l'en-tête de page ici...
    // y += 40;

    while (indexElement < lesElements.Count)
    {
        // Vérifie si l'impression de la ligne courante dépasserait la marge inférieure
        if (y + hauteurLigne > e.MarginBounds.Bottom)
        {
            e.HasMorePages = true; // Demande une nouvelle page
            return;                // Interrompt la méthode (indexElement conserve sa valeur !)
        }

        // Dessin de l'élément courant (lesElements[indexElement]) à la position (x, y)
        e.Graphics.DrawString(lesElements[indexElement].ToString(), this.Font, Brushes.Black, x, y);

        // Avance la position verticale et passe à l'élément suivant
        y += hauteurLigne;
        indexElement++;
    }
}
```

## Repères de coordonnées utiles (`e.MarginBounds`)

| Propriété | Signification |
| :--- | :--- |
| **`e.MarginBounds.Left`** | Coordonnée `X` de départ (marge gauche). |
| **`e.MarginBounds.Right`** | Coordonnée `X` maximale à droite (marge droite). |
| **`e.MarginBounds.Top`** | Coordonnée `Y` de départ (marge supérieure). |
| **`e.MarginBounds.Bottom`** | Coordonnée `Y` maximale en bas avant de changer de page (marge inférieure). |
| **`e.MarginBounds.Width`** | Largeur totale disponible entre les marges gauche et droite. |