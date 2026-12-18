
Cette documentation décrit l'état du code de la solution au moment de sa rédaction. Elle distingue les fonctions réellement implémentées des écrans incomplets ou non reliés au menu. Les noms de fichiers correspondent aux classes des formulaires Windows Forms.

## Parcours général

L'application démarre par une [connexion](FrmConnexion.md) à MySQL. Après authentification et chargement de la session, elle affiche le [menu principal](FrmMenu.md). Les écrans accessibles à partir de ce menu partagent le [cadre commun](FrmBase.md) et la même session en mémoire. La base, ses vues et ses procédures stockées doivent être disponibles : leur définition n'est pas présente dans les fichiers de la solution examinés.

## Formulaires

| Domaine | Formulaire | Objet |
| --- | --- | --- |
| Général | [FrmConnexion](FrmConnexion.md) | Authentification et ouverture de session |
| Général | [FrmBase](FrmBase.md) | Cadre et navigation communs |
| Général | [FrmMenu](FrmMenu.md) | Accueil et accès aux fonctions |
| Médicament | [FrmMedicament](FrmMedicament.md) | Consultation d'une fiche médicament |
| Praticien | [FrmPraticienListe](FrmPraticienListe.md) | Liste des praticiens |
| Praticien | [FrmListePraticien](FrmListePraticien.md) | Autre formulaire lié aux praticiens |
| Praticien | [FrmPraticienAjout](FrmPraticienAjout.md) | Ajout d'un praticien |
| Praticien | [FrmPraticienModification](FrmPraticienModification.md) | Modification d'un praticien |
| Visite | [FrmVisiteAjout](FrmVisiteAjout.md) | Programmation d'un rendez-vous |
| Visite | [FrmVisiteModification](FrmVisiteModification.md) | Déplacement ou annulation d'un rendez-vous |
| Visite | [FrmVisiteConsultation](FrmVisiteConsultation.md) | Consultation des visites |
| Visite | [FrmVisiteBilan](FrmVisiteBilan.md) | Saisie d'un bilan et d'échantillons |
| Visite | [FrmVisiteImpression](FrmVisiteImpression.md) | Impression des rendez-vous |
| Présentation | [FrmInscription](FrmInscription.md) | Formulaire d'inscription actuellement vide |


