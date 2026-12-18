## Rôle

`FrmBase` est le formulaire de base dont héritent le menu et plusieurs écrans métier. Il fournit le bandeau, le titre, le visiteur connecté et la navigation. Son constructeur de production reçoit une `Session` partagée ; le constructeur sans paramètre est destiné au concepteur. Il ne constitue pas un écran métier autonome dans le parcours principal.

## Éléments communs

- Bandeau inférieur : libellé GSB et nom du visiteur issu de `session.NomVisiteur`.
- Titre central (`lblTitre`), renseigné par chaque formulaire dérivé.
- Barre de menus ci-dessous. Les raccourcis sont configurés mais leur affichage est désactivé dans les menus.
- À l'exécution, taille minimale et maximale fixées à 1 400 × 1 000, bordure fixe, agrandissement désactivé et centrage sur la zone de travail de l'écran.

## Navigation

| Menu | Action | Raccourci configuré | Formulaire ouvert |
| --- | --- | --- | --- |
| Visite | Nouveau rendez-vous | Alt+R | [FrmVisiteAjout](FrmVisiteAjout.md) |
| Visite | Déplacer ou annuler un rendez-vous | Alt+D | [FrmVisiteModification](FrmVisiteModification.md) |
| Visite | Imprimer les rendez-vous | Alt+I | [FrmVisiteImpression](FrmVisiteImpression.md) |
| Visite | Enregistrer un bilan | Alt+B | [FrmVisiteBilan](FrmVisiteBilan.md) |
| Visite | Liste des visites | Alt+V | [FrmVisiteConsultation](FrmVisiteConsultation.md) |
| Médicament | Fiche médicament | Alt+M | [FrmMedicament](FrmMedicament.md) |
| Praticien | Liste | Alt+P | [FrmPraticienListe](FrmPraticienListe.md) |
| Praticien | Ajouter | Alt+A | [FrmPraticienAjout](FrmPraticienAjout.md) |
| Praticien | Mettre à jour | Alt+U | [FrmPraticienModification](FrmPraticienModification.md) |

## Disponibilité et cycle de vie

Au chargement du cadre, la modification des rendez-vous est activée si `MesVisites` contient une visite dont la date est supérieure ou égale à l'heure courante ; l'enregistrement d'un bilan si une visite est passée ou à l'heure courante et possède un bilan nul ; la consultation si au moins une visite existe. Ces décisions sont prises à partir des données en mémoire au chargement du formulaire.

Une action crée et affiche le formulaire cible avec la même session. Depuis `FrmMenu`, le menu est masqué ; depuis un autre formulaire dérivé, le formulaire courant est fermé. Le gestionnaire de fermeture du cadre demande la fin du thread si `Application.OpenForms.Count` vaut 1. Le comportement précis des écrans secondaires est décrit dans leurs propres fiches.

## Sources

`Interface\FrmBase.cs`, `Interface\FrmBase.Designer.cs`, `Metier\Session.cs` et les formulaires cibles listés ci-dessus.
