## Rôle et accès

Le menu est affiché par `Program.Main` après la connexion réussie. Il hérite de [FrmBase](FrmBase.md), reçoit la session initialisée et donne accès aux fonctionnalités de visites, médicaments et praticiens.

## Éléments affichés

- Titre **Gestion des visites**, défini au chargement.
- Logo GSB au centre, sans interaction définie dans le code.
- Barre de menus et bandeau du visiteur hérités de `FrmBase` ; les actions, raccourcis et conditions d'activation sont détaillés dans la [fiche du cadre commun](FrmBase.md).

## Utilisation et comportement

Choisir une commande du menu pour ouvrir l'écran correspondant. Le menu principal est alors masqué et l'écran reçoit la même session. Les listes et règles d'activation sont fondées sur les données présentes dans cette session. La fermeture et la navigation relèvent du comportement commun décrit dans `FrmBase`.

Il n'y a pas de formulaire de saisie ni d'enregistrement direct depuis cet écran. La présence d'un menu ne signifie pas que tous les parcours ou écrans secondaires sont complets : consulter leur documentation respective.

## Sources

`Interface\Program.cs`, `Interface\FrmMenu.cs`, `Interface\FrmMenu.Designer.cs`, `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs`.
