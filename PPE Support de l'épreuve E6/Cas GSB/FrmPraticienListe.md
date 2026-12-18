## Rôle et accès

`FrmPraticienListe` présente un tableau récapitulatif des praticiens de la session. Il hérite de `FrmBase` et reçoit une `Session` au constructeur. Dans le menu commun, **Praticien > Liste** appelle `listePraticien_Click`, qui ouvre ce formulaire ; le raccourci déclaré est `Alt+P`. `FrmBase.ouvrirFormulaire` affiche le nouvel écran, masque `FrmMenu` s'il est l'écran courant ou ferme l'autre formulaire courant.

Ne pas confondre avec `FrmListePraticien`, écran séparé comportant une fiche et des détails de visite : le menu Liste n'instancie pas ce dernier.

## Tableau et commandes

La grille `dgvPraticiens` occupe le panneau central. Les colonnes, dans l'ordre, sont :

1. **Nom et prénom** : `Praticien.NomPrenom` ;
2. **Téléphone** ;
3. **Email** ;
4. **Adresse** : rue, puis code postal et ville sur une nouvelle ligne ;
5. **Date dernière visite** : date longue ou « Aucune visite ».

La sélection porte sur une ligne unique ; les cellules ne sont éditables que par programmation et l'utilisateur ne peut ni ajouter ni supprimer de ligne. L'écran n'associe pas de gestionnaire de sélection à une fiche détaillée et ne propose pas de commande propre de modification, de filtre ou de recherche. La navigation commune de `FrmBase` reste disponible.

## Déroulement, règles et données

Au chargement, `FrmPraticien_Load` règle le titre et la grille, puis parcourt `session.MesPraticiens`. Pour chaque praticien, il filtre `session.MesVisites` par référence (`LePraticien == p`) et prend le dernier élément résultant. Si la liste est vide, il affiche « Aucune visite » ; sinon, il formate `DateEtHeure` en date longue selon la culture courante. Toutes les cellules de la ligne sont rouges si aucune visite n'existe ou si `(DateTime.Today - DateEtHeure).Days > 56`. Il n'existe pas de validation de saisie ni d'écriture de données dans ce formulaire.

`Session` conserve les listes en mémoire. Au chargement de la session, `Passerelle.chargerDonneesSession` lit notamment `mespraticiens` et `mesVisites` et construit les visites avec les objets praticiens correspondants. Cet écran ne relit pas directement la base.

## Limites observées

- La « dernière visite » est le dernier élément dans l'ordre courant de la liste filtrée, pas nécessairement la date maximale ni la dernière visite passée. La requête de chargement de `mesVisites` n'a pas d'`ORDER BY` et `FrmVisiteAjout` ajoute une visite sans trier à cet endroit ; une visite future peut aussi être retenue.
- Le test de retard se base sur les jours entiers depuis minuit (`DateTime.Today`), strictement supérieurs à 56, et non sur 56 jours glissants depuis l'heure actuelle.
- Le tableau est construit au chargement, sans actualisation propre pendant sa vie. Le lien aux visites repose sur les mêmes instances de `Praticien`, non sur une comparaison d'identifiants.

## Références

- `Interface\FrmPraticienListe.cs` et `Interface\FrmPraticienListe.Designer.cs` : présentation et remplissage.
- `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs` : accès et raccourci ; `Interface\FrmListePraticien.cs` : écran distinct.
- `Metier\Session.cs`, `Metier\Praticien.cs`, `Metier\Visite.cs` : données et relation ; `Donnee\Passerelle.cs` : chargement initial.
- `Interface\FrmVisiteAjout.cs` : ajout de visite en mémoire.
