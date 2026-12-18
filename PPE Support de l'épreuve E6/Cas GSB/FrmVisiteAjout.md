## Rôle et accès

Ce formulaire programme un rendez-vous de visite pour un praticien et un motif. Il reçoit une `Session` dans son constructeur (`FrmVisiteAjout(Session)`), via la classe de base `FrmBase`.

Il est ouvert depuis le menu **Visite > Nouveau Rendez-vous** (`programmerRendezVous` dans `FrmBase`). Le menu n’est pas conditionné à la présence de rendez-vous : l’accès à l’ajout est donc disponible dès lors que l’utilisateur est dans l’interface de base.

## Champs et commandes

- **Praticien** (`cbxPraticien`) : liste alimentée par `session.MesPraticiens`, affichant `NomPrenom` et associant l’identifiant `Id`. La liste est non éditable et le premier élément est présélectionné.
- **Motif** (`cbxMotif`) : liste alimentée à partir de `session.LesMotifs`, affichant `Libelle` et associant `Id`. La liste est réglée en sélection seule dans le code.
- **Date et heure** (`dtpDate`) : sélecteur au format `dd/MM/yyyy HH:mm`.
- **Ajouter** (`btnAjouter`) : vérifie les règles de date puis enregistre le rendez-vous.
- **Rendez-vous déjà enregistrés** (`dgvVisites`) : tableau d’information avec date, heure, ville du praticien et nom du praticien. Les lignes sont en lecture seule et triées par date/heure dans ce formulaire.

Le panneau principal est centré horizontalement au chargement et lors d’un redimensionnement. Le formulaire est conçu avec une taille fixe (1400 × 1000 dans le designer).

## Déroulement et données

Au chargement, le formulaire initialise les listes et le sélecteur de date, configure le tableau, puis affiche les visites de la session dont `Bilan` est nul. Le tableau est alimenté depuis `session.MesVisites`; il ne réalise pas de lecture directe de la base.

À l’action **Ajouter**, les contrôles suivants sont appliqués dans cet ordre :

1. La date/heure doit être ultérieure à `DateTime.Now`.
2. Le jour ne doit pas être un dimanche.
3. L’heure doit être comprise entre 8 h inclus et 19 h exclu (`Hour < 8` ou `Hour >= 19` est rejeté).
4. Le praticien choisi ne doit pas déjà avoir, dans `session.MesVisites`, de visite dont le bilan est nul.

Si les contrôles passent, le formulaire appelle `Passerelle.ajouterRendezVous(p.Id, m.Id, date)`. Cette passerelle exécute la procédure stockée `ajouterRendezVous` et retourne l’identifiant créé. Le formulaire construit ensuite un objet métier `Visite`, l’ajoute à `session.MesVisites`, rafraîchit le tableau, affiche une confirmation et active l’entrée de menu `modifierRendezVous`.

Les erreurs de l’appel et de la mise à jour sont affichées dans une boîte de dialogue. La validation métier de date est réalisée ici, tandis que l’écriture relationnelle est déléguée à `Passerelle`.

## Validations et limites observées

- Le contrôle de conflit porte sur le praticien et l’existence d’une visite sans bilan, **pas** sur le chevauchement de date/heure. Ainsi, toute visite sans bilan chez ce praticien bloque une nouvelle programmation, même si elle est à un autre moment; inversement, le formulaire ne vérifie pas les conflits horaires avec d’autres praticiens.
- Aucune borne maximale de date n’est configurée dans ce formulaire.
- Le code présélectionne `cbxPraticien.SelectedIndex = 0` sans vérifier qu’il existe au moins un praticien; un ensemble vide n’est pas traité explicitement.
- Le tableau n’affiche que les visites sans bilan, y compris sans filtre explicite sur leur date; son titre « déjà enregistrés » ne signifie donc pas « futurs seulement ».
- La liste est mise à jour dans la session après l’insertion. Le formulaire ne recharge pas les données depuis la base.

## Références de code

- `Interface\FrmVisiteAjout.cs` — initialisation, règles de validation, ajout, alimentation du tableau.
- `Interface\FrmVisiteAjout.designer.cs` — contrôles et branchements d’événements.
- `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs` — menu d’accès et activation de l’entrée de modification.
- `Metier\Session.cs` et `Metier\Visite.cs` — données conservées en session et construction de la visite.
- `Donnee\Passerelle.cs` — appel à la procédure de création du rendez-vous.
