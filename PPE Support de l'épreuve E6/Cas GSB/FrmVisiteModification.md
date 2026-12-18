## Rôle et accès

Le formulaire permet de déplacer la date et l’heure d’un rendez-vous sans bilan, ou de l’annuler. Il reçoit la session courante par son constructeur `FrmVisiteModification(Session)` et hérite de `FrmBase`.

L’accès est fourni par **Visite > Déplacer ou annuler un rendez-vous**. Dans `FrmBase`, ce menu est activé si la session contient au moins une visite dont `DateEtHeure >= DateTime.Now`. Cette condition d’accès ne vérifie pas le bilan.

## Champs, commandes et tableau

- **`dgvVisites`** présente les visites dont `Bilan` est nul. La première colonne contient l’objet `Visite` mais est masquée; les colonnes visibles sont l’icône d’annulation, la date, l’heure, la ville et le praticien. Une seule ligne peut être sélectionnée.
- **Panneau de détail** : `lblDate` et `lblNom` affichent la date/heure initiale et le praticien correspondant à la ligne sélectionnée.
- **`dtpDate`** choisit la nouvelle date et l’heure.
- **Modifier** (`btnModifier`) enregistre la nouvelle planification pour la ligne sélectionnée.
- **Icône de suppression** : un clic sur la colonne `Supprimer` demande confirmation avant l’annulation.

Le panneau central est centré horizontalement. Le tableau est construit dynamiquement en lecture seule; la sélection d’une ligne met à jour le détail et la borne minimale du sélecteur.

## Déroulement et persistance

Au chargement, le sélecteur est configuré, puis le formulaire crée une ligne pour chaque visite de la session dont le bilan est nul. La liste n’est pas filtrée sur les rendez-vous futurs et aucun tri propre au formulaire n’est appliqué. La première ligne est sélectionnée automatiquement. Si aucune ligne n’existe, le panneau et le tableau sont masqués et un message indique qu’il n’y a plus de rendez-vous.

Lors d’un déplacement, l’objet `Visite` est récupéré depuis la cellule masquée. `Passerelle.modifierRendezVous(v.Id, nouvelleDate)` appelle la procédure stockée correspondante; après succès, `v.deplacer` met à jour l’objet en mémoire, la collection de session est triée et le tableau est rafraîchi.

Lors d’une annulation, le clic n’est traité que s’il provient de la colonne d’image `Supprimer`. Après confirmation, `Passerelle.supprimerRendezVous(v.Id)` supprime le rendez-vous en base; l’objet est ensuite retiré de `session.MesVisites` et la liste est rafraîchie. Les exceptions sont présentées par boîte de dialogue.

## Bornes et validations observées

- À l’ouverture, la borne minimale est calculée par `DateTime.Now.AddHours(2).AddMinutes(-DateTime.Now.Minute)`; si ce résultat tombe un dimanche ou si son heure est au moins 19 h, le code la remplace par `DateTime.Today.AddDays(1).AddHours(8)`. La borne maximale est `DateTime.Today + 60 jours + 19 heures`.
- Lorsqu’une visite passée est sélectionnée, le même calcul de borne minimale est effectué; pour une visite future, la borne minimale est réglée sur la date/heure de cette visite.
- Le remplacement par « demain à 8 h » ne recontrôle pas le jour obtenu : si l’on est samedi et que la condition est déclenchée, la borne minimale peut être fixée au dimanche à 8 h.
- Le bouton **Modifier** ne réalise pas de validation métier supplémentaire : il transmet directement la valeur du `DateTimePicker`. Aucune vérification explicite de dimanche, de plage horaire 8–19 h, ni de conflit de rendez-vous n’apparaît dans ce formulaire.
- Les dates minimales/maximales du contrôle constituent les seules contraintes de saisie vérifiées localement. Les dates passées sans bilan restent affichables dans la liste et peuvent être sélectionnées.
- L’activation du menu dans `FrmBase` et le contenu du tableau reposent sur des critères différents : le menu demande une visite non passée, alors que le tableau inclut toute visite sans bilan.

## Références de code

- `Interface\FrmVisiteModification.cs` — sélection, affichage, contraintes du sélecteur, déplacement et suppression.
- `Interface\FrmVisiteModification.Designer.cs` — contrôles, colonnes et événements.
- `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs` — menu d’accès et condition d’activation.
- `Metier\Session.cs` et `Metier\Visite.cs` — collection de session et mise à jour de la date en mémoire.
- `Donnee\Passerelle.cs` — procédures stockées de modification et de suppression.
