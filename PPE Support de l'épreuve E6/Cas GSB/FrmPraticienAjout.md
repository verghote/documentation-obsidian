## Rôle et accès

Ce formulaire enregistre un nouveau praticien. Il hérite de `FrmBase` et reçoit la `Session` active. Le menu commun **Praticien > Ajouter** ouvre `FrmPraticienAjout` (`Alt+A` est déclaré dans le designer) ; `FrmBase.ouvrirFormulaire` affiche la nouvelle fenêtre, masque `FrmMenu` ou ferme le formulaire courant selon son type.

## Champs et commandes

| Contrôle | Fonction |
| --- | --- |
| `txtNom`, `txtPrenom`, `txtRue` | Saisie de l'identité et de la rue. |
| `txtVille` | Saisie avec suggestions `SuggestAppend` issues des noms de `session.MesVilles`. Le code postal est déduit de l'objet ville ; aucun champ de code postal n'est présenté. |
| `mtbTelephone` | Téléphone avec masque `00 00 00 00 00`. |
| `txtEmail` | Adresse email. |
| `cbxType` | Type sélectionné parmi `session.LesTypesPraticien`, affiché par `Libelle`. |
| `cbxSpecialite` | Spécialité facultative parmi `session.LesSpecialites`, affichée par `Libelle`. |
| `btnAjouter` | Déclenche les contrôles puis l'enregistrement. |

Les listes type et spécialité proposent l'autocomplétion à partir de leurs éléments. Des labels d'erreur rouges, initialement masqués, sont prévus pour les champs contrôlés. Au chargement, le code préremplit nom, prénom, email, rue, ville et téléphone avec des valeurs de test ; le type et la spécialité ne sont pas préselectionnés explicitement.

## Validation

Au clic, tous les contrôles sont exécutés avant la décision d'ajouter :

- Nom, prénom et rue doivent contenir autre chose que des espaces (`IsNullOrWhiteSpace`). Ils ne sont pas automatiquement élagués.
- La ville ne doit pas être la chaîne vide et doit correspondre à un nom de `MesVilles` après conversion en minuscules ; le nom est ensuite remis à la casse de l'objet trouvé. Il n'y a pas de suppression des espaces avant la comparaison. Si plusieurs objets ont le même nom, `Find` retient le premier.
- L'email doit être non vide et correspondre à `^[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*[.][a-zA-Z]{2,3}$`. Cette expression limite notamment le suffixe final à deux ou trois lettres et ne couvre pas toutes les adresses valides.
- Les dix positions obligatoires du masque de téléphone doivent être renseignées (`MaskFull`) ; le code ne vérifie pas davantage la validité du numéro.
- Un élément de type doit être sélectionné (`SelectedIndex != -1`). La spécialité peut rester sans sélection. Le commentaire indiquant que les listes peuvent rester vides est donc incorrect pour le type.

Un échec affiche le message associé et empêche l'appel d'ajout ; les messages correspondants sont masqués quand les contrôles réussissent.

## Enregistrement et données

1. `ajouter` retrouve la ville normalisée, prend son `Code` comme code postal et extrait les identifiants du type et, éventuellement, de la spécialité.
2. Il appelle `Passerelle.ajouterPraticien`, qui ouvre une connexion, exécute la procédure MySQL `ajouterPraticien` avec des paramètres et renvoie `LastInsertedId`. Les définitions et contraintes de cette procédure ne figurent pas dans les fichiers SQL du projet observés.
3. Si l'appel réussit, le formulaire construit un `Praticien` avec les valeurs de saisie et les objets de référence de la session, l'ajoute à `MesPraticiens`, puis trie la collection par `NomPrenom` selon la culture courante.
4. Il vide les champs et sélections, puis affiche « Praticien ajouté ». Une exception dans le bloc d'enregistrement est affichée dans une boîte de dialogue ; il n'y a pas de compensation explicite si une erreur survient après l'écriture en base.

Les villes, types, spécialités et praticiens sont chargés initialement par `Passerelle.chargerDonneesSession`. La ville provient de `mesVilles` (`nom`, `codePostal`).

## Limites observées

- **Inversion ville/code postal à l'appel** : le formulaire passe `(nom, prenom, rue, ville, codePostal, ...)`, alors que la signature de `Passerelle.ajouterPraticien` attend `(nom, prenom, rue, codePostal, ville, ...)`. La passerelle affecte donc la ville saisie à `_codePostal` et le code postal à `_ville`. L'objet ajouté en mémoire utilise, lui, le bon ordre ; selon la procédure et les contraintes de base non fournies, l'écriture peut échouer ou conserver des données inversées.
- Les valeurs de test sont préremplies à chaque ouverture et peuvent être soumises si elles satisfont les contrôles et si un type est choisi.
- La spécialité absente est transmise sous forme `null` à `AddWithValue`, sans conversion explicite en `DBNull.Value` dans cette méthode ; le résultat dépend du connecteur et de la procédure.
- Aucune détection de doublon n'est implémentée dans le formulaire ; d'éventuelles règles de base ne sont pas déductibles ici.

## Références

- `Interface\FrmPraticienAjout.cs` et `Interface\FrmPraticienAjout.Designer.cs` : champs, événements, validation et appel.
- `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs` : menu et navigation.
- `Donnee\Passerelle.cs` : chargement de session et procédure d'ajout ; `Metier\Session.cs`, `Metier\Ville.cs`, `Metier\Praticien.cs`, `Metier\TypePraticien.cs`, `Metier\Specialite.cs` : données métier.
