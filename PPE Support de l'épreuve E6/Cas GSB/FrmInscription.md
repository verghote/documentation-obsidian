## État actuel

Ce formulaire existe dans le projet mais n'implémente pas encore de parcours d'inscription. Son constructeur appelle uniquement `InitializeComponent` ; le concepteur définit une fenêtre intitulée `FrmInscription`, sans champs, liste, bouton ni gestionnaire métier. Il n'hérite pas du cadre commun.

Aucune commande de navigation du menu commun ne l'ouvre. La passerelle contient une méthode `ajouterInscription(int idPresentation)`, mais le formulaire ne l'appelle pas. Il ne faut donc pas interpréter la présence de cette méthode comme une fonctionnalité d'inscription opérationnelle.

## Utilisation et données

Aucun scénario utilisateur, validation, chargement de présentation ou enregistrement n'est mis en place dans ce formulaire. La fenêtre pourrait être instanciée par du code futur, mais aucun point d'accès n'est défini dans le menu existant.

## Sources

`Interface\FrmInscription.cs`, `Interface\FrmInscription.Designer.cs`, `Interface\FrmBase.cs` et `Donnee\Passerelle.cs`.
