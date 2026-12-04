# Analyse du code et pistes d'amélioration

## Périmètre et méthode

Analyse statique des formulaires Windows Forms et des couches `Metier` et `Donnee` de la solution. Les constats ci-dessous décrivent le code présent, non des résultats de tests exécutés avec la base. Les définitions SQL des vues et procédures stockées ne figurent pas dans les fichiers de la solution examinés : leurs contrats et contrôles doivent être vérifiés séparément. Les priorités sont indicatives et reflètent l'impact potentiel ; cette analyse n'est pas un audit de sécurité exhaustif.

## Priorité haute

### 1. Corriger la composition affichée dans la fiche médicament

- **Constat :** `Interface\FrmMedicament.cs`, méthode `cbxMedicament_SelectedIndexChanged`, affecte `ContreIndication` à la fois à la composition et aux contre-indications, alors que `Metier\Medicament.cs` expose `Composition`.
- **Conséquence :** l'utilisateur ne voit pas la composition réelle et peut la confondre avec une contre-indication.
- **Proposition :** affecter `Composition` au champ correspondant et tester une fiche dont composition et contre-indications sont différentes. Rendre les champs de consultation non modifiables ou proposer explicitement une fonctionnalité de sauvegarde : actuellement ils sont éditables sans traitement d'enregistrement.

### 2. Retirer les identifiants prédéfinis du formulaire de connexion

- **Constat :** `Interface\FrmConnexion.cs`, gestionnaire `FrmConnexion_KeyDown`, préremplit un couple d'identifiants codé en dur au raccourci `Alt+Entrée`.
- **Conséquence :** des identifiants présents dans le code ou le binaire peuvent être divulgués et utilisés si le compte existe encore ; le raccourci est accessible dans l'interface.
- **Proposition :** supprimer le raccourci et les secrets du code, renouveler les identifiants concernés s'ils sont actifs, puis vérifier les droits du compte. Prévoir des données de développement distinctes et non distribuées avec l'application.

### 3. Identifier les échantillons par médicament, pas uniquement par nom

- **Constat :** `Metier\Visite.cs` stocke les échantillons dans un `SortedDictionary<Medicament, int>` ; `Metier\Medicament.cs` compare les clés uniquement par `Nom`, propriété qui reste modifiable.
- **Conséquence :** deux médicaments de même nom sont considérés comme la même clé et leurs quantités peuvent être cumulées ; modifier le nom d'une clé après insertion peut aussi compromettre les recherches dans la collection.
- **Proposition :** fonder l'identité de la collection sur un identifiant stable et unique, séparer identité et ordre d'affichage, et tester les noms identiques et les modifications de libellé.

### 4. Préserver la cohérence du bilan en cas d'échec ou d'abandon

- **Constat :** `Interface\FrmVisiteBilan.cs` modifie les échantillons de la visite en session pendant la saisie et affecte le bilan et les médicaments avant d'appeler `Passerelle.enregistrerBilan`. La transaction SQL est annulée en cas d'échec, mais les mutations de l'objet ne sont pas annulées.
- **Conséquence :** la session peut présenter un bilan ou des échantillons absents de la base après une erreur, ou conserver des modifications d'échantillons non enregistrées lorsque l'utilisateur quitte la saisie.
- **Proposition :** travailler sur un brouillon distinct et ne répercuter les modifications dans la session qu'après validation de la transaction ; tester l'échec de chaque étape et l'abandon de saisie.

### 5. Harmoniser les règles de déplacement des rendez-vous

- **Constat :** `Interface\FrmVisiteAjout.cs` vérifie le dimanche et les conflits de rendez-vous ; `Interface\FrmVisiteModification.cs` ne reproduit pas ces contrôles avant l'appel à la passerelle. Son calcul de date minimale peut également proposer un dimanche. La liste de modification filtre les visites sans bilan plutôt que les seules visites futures.
- **Conséquence :** la modification peut accepter côté interface des choix refusés à la création ou proposer des visites passées sans bilan ; on ne peut pas déduire des sources disponibles si la base applique d'autres contrôles.
- **Proposition :** partager une validation métier unique pour l'ajout et le déplacement, déterminer explicitement l'éligibilité des visites passées et vérifier également les contraintes côté base. Tester notamment le samedi soir, les dimanches, les chevauchements et les bornes horaires.

### 6. Corriger l'enregistrement de la ville et du code postal

- **Constat :** `Interface\FrmPraticienAjout.cs` passe la ville avant le code postal à `Passerelle.ajouterPraticien`, dont la signature attend l'ordre inverse. L'objet construit dans la session utilise le bon ordre.
- **Conséquence :** la procédure reçoit ces deux valeurs inversées ; selon ses contraintes, l'ajout peut échouer ou enregistrer une adresse erronée, tandis que la session présente une adresse différente.
- **Proposition :** corriger l'ordre et tester l'ajout, puis relire l'adresse en base et après reconnexion avec des valeurs distinctes. Envisager un objet typé ou des arguments nommés pour éviter les inversions de chaînes de même type.

### 7. Fiabiliser la modification d'un praticien

- **Constat :** `Interface\FrmPraticienModification.cs` modifie l'objet de session avant l'appel à la base ; `Donnee\Passerelle.cs` ne transmet pas le prénom modifié à la procédure `modifierPraticien`. L'échec ne restaure pas l'objet.
- **Conséquence :** le prénom modifié n'est pas transmis par le client et peut différer après rechargement ; une erreur de persistance peut laisser d'autres champs incohérents en mémoire.
- **Proposition :** vérifier et adapter le contrat SQL du prénom ; valider les sélections et persister les nouvelles valeurs avant de les appliquer à la session. Tester succès, erreur et reconnexion.

## Priorité moyenne

### 8. Fiabiliser la connexion et les diagnostics

- **Constat :** `Donnee\Passerelle.cs` construit la configuration de connexion avec un serveur et une base fixes et conserve la chaîne dans un champ statique. `Interface\FrmConnexion.cs` classe les erreurs MySQL en recherchant du texte dans le message et affiche directement le message d'autres exceptions.
- **Conséquence :** déploiement et tests dépendent de la configuration locale ; la classification varie selon le texte ou la langue des erreurs, et des détails techniques peuvent être exposés à l'utilisateur. La chaîne reste en mémoire pour les opérations ultérieures.
- **Proposition :** externaliser serveur et base sans stocker de secret dans la configuration versionnée ; utiliser un constructeur de chaîne adapté, classifier les erreurs par code, afficher un message utilisateur approprié et conserver un diagnostic contrôlé sans données sensibles. Revoir la durée de conservation des identifiants en fonction des besoins de connexion.

### 9. Encapsuler et actualiser les données de session

- **Constat :** `Metier\Session.cs` expose directement des listes modifiables ; `Interface\FrmBase.cs` calcule au chargement l'activation des menus à partir de ces listes et de `DateTime.Now`.
- **Conséquence :** toute partie du programme peut modifier les collections sans préserver les relations métier ; les données et les états de menus ne reflètent pas nécessairement les modifications externes ou le passage du temps tant qu'ils ne sont pas recalculés.
- **Proposition :** exposer des collections en lecture seule et centraliser les mutations ainsi que la synchronisation avec la base ; actualiser les commandes aux moments pertinents et tester les limites temporelles et la cohérence après chaque opération.

### 10. Vérifier les contrats de la base et la récupération des identifiants

- **Constat :** `Donnee\Passerelle.cs` utilise des vues, des procédures stockées et des dictionnaires indexés par identifiants, et récupère les identifiants d'ajout via `LastInsertedId`. Les définitions SQL ne sont pas fournies dans la solution examinée.
- **Conséquence :** la validité des droits, des correspondances entre vues et de la valeur renvoyée par chaque procédure ne peut pas être établie par la seule lecture du client. Des références incohérentes provoqueraient une erreur de chargement.
- **Proposition :** versionner schéma, vues et procédures sans secrets ; documenter leur contrat et tester contre MySQL les ajouts, identifiants retournés, contraintes, droits et références manquantes. La transaction utilisée pour l'enregistrement du bilan et des échantillons est à conserver et à tester en cas d'échec.

### 11. Compléter ou retirer les fonctionnalités non abouties

- **Constat :** `Interface\FrmInscription.cs` et son concepteur définissent une fenêtre vide, sans accès dans le menu ni appel à `Passerelle.ajouterInscription`. De plus, le constructeur de `Metier\Presentation.cs` reçoit un sujet mais ne le conserve pas.
- **Conséquence :** l'existence de ces classes et méthodes peut laisser croire qu'un parcours d'inscription est disponible alors qu'il n'est pas relié à l'interface.
- **Proposition :** définir le besoin et implémenter l'affichage, les validations et l'inscription de bout en bout, ou retirer clairement le code inutilisé si la fonctionnalité n'est pas prévue. Tester les droits, doublons et erreurs à partir du contrat SQL réel.

### 12. Améliorer l'adaptation aux écrans et l'accessibilité

- **Constat :** `Interface\FrmBase.cs` impose une fenêtre de 1 400 × 1 000 et la centre sur la zone de travail. Le designer masque l'affichage des raccourcis du menu ; les champs de connexion sont présentés avec des icônes.
- **Conséquence :** sur un écran ou une zone de travail plus petits, des parties de la fenêtre peuvent être hors écran ; les raccourcis sont moins découvrables et l'identification des champs dépend notamment de leur présentation visuelle.
- **Proposition :** rendre la disposition adaptable avec tailles minimales réalistes et défilement si nécessaire ; afficher ou documenter les raccourcis et vérifier libellés accessibles, navigation clavier et mise à l'échelle Windows.

### 13. Corriger le suivi des visites par praticien

- **Constat :** `FrmPraticienListe` et `FrmListePraticien` prennent le dernier élément de la liste de visites, sans rechercher la dernière date ni exclure les visites futures. `FrmVisiteModification` retire une visite annulée de `session.MesVisites` mais pas de la liste interne de `Praticien`, dont dépend `NbVisite`.
- **Conséquence :** la dernière visite et la mise en évidence associée peuvent être incorrectes ; après annulation, le compteur peut rester supérieur à zéro et masquer le bouton de suppression du praticien.
- **Proposition :** définir la dernière visite pertinente et la calculer explicitement par date ; maintenir les deux côtés de la relation lors de l'annulation. Tester les visites non triées, futures et annulées.

### 14. Fiabiliser l'impression et la consultation des visites

- **Constat :** `Interface\FrmVisiteImpression.cs` dessine toutes les lignes sur une page, impose `HasMorePages = false` et compare les valeurs complètes des dates de début et de fin. `Interface\FrmVisiteConsultation.cs` affiche des identifiants dans la liste des médicaments et la colonne d'échantillons intitulée « Nom ».
- **Conséquence :** des rendez-vous peuvent dépasser la zone imprimable ou être exclus par l'heure des bornes ; les identifiants affichés peuvent être moins compréhensibles que les noms attendus.
- **Proposition :** paginer selon la zone imprimable, définir clairement l'inclusion des journées, tester aperçu et impression directe, et afficher les noms ou préciser que les valeurs sont des références.

## Validation recommandée

1. Ajouter des tests ciblés sur les règles métier, les clés d'échantillons, les limites de dates et les échecs de persistance ; aucun projet de test n'a été repéré dans la solution examinée.
2. Prévoir des tests d'intégration MySQL isolés pour les vues et procédures stockées, avec jeu de données contrôlé et sans secrets versionnés.
3. Vérifier manuellement chaque parcours d'interface, notamment données vides, saisies invalides, échecs de connexion et affichage sur différentes résolutions. Les fiches de formulaires détaillent les comportements actuels à couvrir.
