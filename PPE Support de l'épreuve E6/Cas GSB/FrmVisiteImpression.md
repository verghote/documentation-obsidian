## Rôle et accès

Ce formulaire fournit l’aperçu et l’impression d’une liste de rendez-vous planifiés sur une période. Il reçoit la session en paramètre et hérite de `FrmBase`.

L’accès se fait par **Visite > Imprimer les rendez-vous** (`imprimerRendezvous`). L’entrée de menu n’est pas conditionnée dans `FrmBase`.

## Champs et commandes

- **Du** (`dtpDebut`) : date de début de période.
- **Au** (`dtpFin`) : date de fin de période.
- **Aperçu** (`imgApercu`) : ouvre `PrintPreviewDialog` avec le document configuré.
- **Imprimer** (`imgImprimer`) : ouvre `PrintDialog`, puis lance l’impression si l’utilisateur confirme.
- **`message`** informe qu’aucun rendez-vous futur n’est disponible; **`messageIntervale`** signale qu’aucun rendez-vous ne correspond à la période.
- Le logo GSB est décoratif (`imgGsb`). Les actions sont déclenchées par clic sur des `PictureBox`, et non par des boutons classiques.

Le document imprimé comporte six colonnes : date, heure, praticien, téléphone, lieu (ville et rue) et motif. Le titre reprend les dates choisies.

## Déroulement et données

Au chargement, `lesVisites` reçoit les visites de `session.MesVisites` dont `DateEtHeure >= DateTime.Now`. Si cette liste est vide, le formulaire affiche « Aucun rendez-vous planifié pour le moment » et masque la zone de saisie. Sinon, il configure les bornes des sélecteurs et centre le panneau.

La date de début va d’aujourd’hui à aujourd’hui + 53 jours; la date de fin va d’aujourd’hui + 7 jours à aujourd’hui + 60 jours. Quand le début change, la borne minimale de fin est ajustée à `dtpDebut.Value.AddDays(7)`. Avant l’aperçu ou l’impression, le code vérifie qu’au moins une visite de la liste chargée se trouve entre les valeurs des sélecteurs, bornes incluses. Sans résultat, un message d’intervalle est affiché.

Pour imprimer, le dialogue de sélection d’imprimante est présenté; `PrintDocument.Print()` n’est appelé qu’après une réponse `OK`. Pour l’aperçu, le document est réglé en paysage et transmis au dialogue d’aperçu. Le rendu est effectué par l’événement `printRendezVous_PrintPage`.

## Limites observées

- Les rendez-vous à imprimer viennent d’une copie filtrée à l’ouverture; les changements ultérieurs de la session ne sont pas rechargés dans ce formulaire.
- La liste conservée par le formulaire n’est pas triée explicitement avant le rendu; l’ordre d’impression est celui de `session.MesVisites`.
- La comparaison de période est faite avec les valeurs complètes des `DateTimePicker` (inclusives), sans normalisation explicite des dates de début/fin aux limites d’une journée.
- Le code actif du rendu dessine toutes les lignes dans un seul événement et fixe `e.HasMorePages = false`; il ne gère donc pas de pagination. Les lignes peuvent dépasser la zone imprimable si elles sont nombreuses.
- Le rendu utilise des largeurs fixes totalisant 970 unités, avec une marge gauche de 50. Le paysage est explicitement activé dans le chemin d’aperçu; le chemin d’impression directe ne modifie pas cette propriété dans son gestionnaire de clic.
- Une deuxième méthode `printRendezVous_PrintPage2` est présente dans le fichier, mais le designer ne la branche pas au `PrintDocument`; le rendu utilisé est `printRendezVous_PrintPage`.

## Références de code

- `Interface\FrmVisiteImpression.cs` — filtrage, bornes, commandes aperçu/impression et rendu du document.
- `Interface\FrmVisiteImpression.Designer.cs` — contrôles et branchement du gestionnaire `PrintPage`.
- `Interface\FrmBase.cs` et `Interface\FrmBase.Designer.cs` — entrée de menu.
- `Metier\Session.cs` et `Metier\Visite.cs` — données des rendez-vous, praticiens et motifs utilisées à l’impression.
