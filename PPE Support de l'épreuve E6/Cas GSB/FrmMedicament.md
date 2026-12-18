## Rôle et accès

Accessible depuis **Médicament > Fiche médicament** dans le [cadre commun](FrmBase.md), cette fiche affiche les propriétés d'un médicament de la session. Le formulaire hérite de `FrmBase` et reçoit la session courante.

## Éléments de l'interface

| Élément | Comportement constaté |
| --- | --- |
| Médicament recherché (`cbxMedicament`) | Liste des médicaments de `session.LesMedicaments`, affichés par nom, avec suggestions et complétion à partir des éléments. |
| Famille | Affiche le libellé de la famille du médicament sélectionné. |
| Composition | Affiche actuellement la contre-indication à cause d'une affectation incorrecte. |
| Effet | Affiche les effets du médicament. |
| Contre-indication | Affiche la contre-indication du médicament. |

## Utilisation

1. Ouvrir la fiche depuis le menu.
2. Saisir ou sélectionner un nom dans la liste. Une sélection déclenche le remplissage des quatre zones.
3. Si l'événement de changement de sélection se produit avec un index à `-1`, une boîte de dialogue demande de sélectionner un médicament.

Les médicaments et leurs familles ont été chargés lors de l'ouverture de la session ; aucune requête n'est exécutée par cette fiche lors d'une sélection. `Medicament` possède bien une propriété `Composition`, mais le formulaire n'utilise pas cette propriété pour le champ correspondant.

## Limites

Les zones de texte ne sont pas configurées en lecture seule, mais aucun bouton ni traitement de sauvegarde n'est présent : modifier leur contenu ne met pas à jour la base. La correction de l'affichage de la composition et la clarification du caractère consultatif sont recensées dans [Améliorations](Ameliorations.md).

## Sources

`Interface\FrmMedicament.cs`, `Interface\FrmMedicament.Designer.cs`, `Metier\Medicament.cs`, `Metier\Session.cs` et `Donnee\Passerelle.cs`.
