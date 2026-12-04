
 L'étudiant doit être capable de :

- Identifier les données à caractère personnel dans une application.
- Distinguer les données personnelles ordinaires des catégories particulières de données.
- Identifier les principes fondamentaux du RGPD.
- Déterminer la base légale d'un traitement.
- Identifier les droits des personnes concernées.
- Distinguer le responsable de traitement du sous-traitant.
- Connaître les principales obligations documentaires.
- Identifier les mesures techniques permettant de protéger les données.
- Comprendre les obligations en cas de violation de données.
- Appliquer les principes du RGPD lors de la conception et du développement d'une application.

# 1. Qualification des données personnelles

## 1.1. Les données à caractère personnel (DCP)

**Définition – Article 4 du RGPD**

Une donnée à caractère personnel est toute information se rapportant à une personne physique identifiée ou identifiable, directement ou indirectement.

L'identification peut notamment être réalisée à partir d'un nom, d'un numéro d'identification, de données de localisation ou d'un identifiant en ligne.

Exemples :

- Nom et prénom.
- Adresse postale.
- Adresse électronique nominative.
- Numéro de téléphone.
- Date de naissance.
- Numéro de sécurité sociale.
- Identifiant de connexion.
- Adresse IP, selon le contexte.
- Identifiant de cookie.
- Données de géolocalisation.
- Photographie permettant d'identifier une personne.
- Identifiant publicitaire.

**À retenir :** une donnée peut être personnelle même si elle ne permet pas, à elle seule, d'identifier directement une personne.

## 1.2. Les données sensibles ou catégories particulières de données

**Article 9 du RGPD**

Le RGPD distingue certaines données particulièrement sensibles, dont le traitement est en principe interdit, sauf exceptions prévues par le règlement.

Les principales catégories sont :

- Données révélant l'origine raciale ou ethnique.
- Opinions politiques.
- Convictions religieuses ou philosophiques.
- Appartenance syndicale.
- Données génétiques.
- Données biométriques utilisées aux fins d'identifier une personne physique de manière unique.
- Données concernant la santé.
- Données concernant la vie sexuelle ou l'orientation sexuelle.

Exemples :

- Dossier médical d'un patient.
- Résultats d'analyses médicales.
- Empreintes digitales utilisées pour identifier une personne.
- Reconnaissance faciale utilisée pour authentifier un utilisateur.
- Informations relatives aux opinions politiques d'un individu.

**Attention :** une photographie n'est pas automatiquement une donnée biométrique sensible. Elle le devient au sens de l'article 9 lorsqu'elle fait l'objet d'un traitement technique spécifique permettant l'identification biométrique unique.

Les données relatives aux condamnations pénales et aux infractions relèvent d'un régime spécifique prévu à l'article 10 du RGPD.
## 1.3. Données anonymisées et pseudonymisées

**Anonymisation :**

Les données sont transformées de manière à ne plus permettre l'identification d'une personne, directement ou indirectement, par des moyens raisonnablement susceptibles d'être utilisés.

Des données véritablement anonymisées ne sont plus soumises au RGPD.

**Pseudonymisation :**

Les données directement identifiantes sont remplacées par un identifiant artificiel. Une information supplémentaire permet éventuellement de retrouver l'identité de la personne.

Exemple :

|Identité initiale|Donnée pseudonymisée|
|---|---|
|Jean Dupont|UTILISATEUR_00452|
|[jean.dupont@mail.fr](mailto:jean.dupont@mail.fr)|ID_00452|

La table de correspondance est conservée séparément et protégée.

**Attention :** les données pseudonymisées restent des données personnelles et demeurent soumises au RGPD.

# 2. Les principes fondamentaux du RGPD

**Article 5 du RGPD**

Tout traitement de données personnelles doit respecter plusieurs principes fondamentaux.
## 2.1. Licéité, loyauté et transparence

Les données doivent être traitées conformément à une base légale et les personnes concernées doivent être informées de manière compréhensible.

Exemple : une application doit expliquer aux utilisateurs pourquoi elle collecte leur adresse électronique et ce qu'elle en fait.
## 2.2. Limitation des finalités

Les données doivent être collectées pour des finalités déterminées, explicites et légitimes.

Elles ne peuvent pas être réutilisées ultérieurement d'une manière incompatible avec les finalités initiales.

Exemple : une adresse électronique collectée pour gérer un compte client ne peut pas être automatiquement utilisée pour envoyer de la publicité sans vérifier la licéité de cette nouvelle utilisation.

Attention : une nouvelle finalité n'impose pas systématiquement un nouveau consentement. Il faut notamment examiner sa compatibilité avec la finalité initiale et identifier une base légale appropriée.
## 2.3. Minimisation des données

Seules les données strictement nécessaires à la réalisation de la finalité doivent être collectées.

Exemple : une application de réservation de rendez-vous n'a pas nécessairement besoin de connaître le numéro de sécurité sociale de l'utilisateur.

## 2.4. Exactitude des données

Les données doivent être exactes et, si nécessaire, tenues à jour.

Exemple : une application doit permettre à un utilisateur de corriger son adresse postale ou son numéro de téléphone.
## 2.5. Limitation de la conservation

Les données ne doivent pas être conservées indéfiniment sous une forme permettant d'identifier les personnes.

L'organisation doit définir des durées de conservation adaptées aux finalités poursuivies.

Exemple :

- Données d'un compte utilisateur : conservation pendant la durée nécessaire à la gestion du compte.
- Compte inactif : suppression ou archivage selon une politique définie.
- Factures : conservation selon les obligations légales applicables.
- Logs : conservation limitée à la durée nécessaire à la sécurité et à la traçabilité.

Il faut distinguer :

- La base active.
- L'archivage intermédiaire, lorsque certaines obligations imposent de conserver les données.
- La suppression ou l'anonymisation à l'issue de la durée prévue.

## 2.6. Intégrité et confidentialité

Les données doivent être protégées contre :

- Les accès non autorisés.
- Les modifications frauduleuses.
- La divulgation accidentelle.
- La perte ou la destruction.
- Les cyberattaques.

Exemples de mesures :

- Contrôle des habilitations.
- Authentification multifacteur lorsque nécessaire.
- Chiffrement.
- Journalisation.
- Sauvegardes.
- Protection contre les injections SQL.

## 2.7. Responsabilité (Accountability)

L'organisation doit être en mesure de démontrer qu'elle respecte les obligations du RGPD.

Il ne suffit pas d'affirmer que les données sont protégées : il faut pouvoir produire des éléments de preuve.

Exemples :

- Registre des traitements.
- Procédures internes.
- Analyses d'impact.
- Contrats avec les sous-traitants.
- Politique de conservation.
- Documentation des mesures de sécurité.
# 3. Les bases légales d'un traitement

**Article 6 du RGPD**

Tout traitement de données personnelles doit reposer sur au moins une base légale.

Les six bases légales sont :

|Base légale|Explication|Exemple|
|---|---|---|
|Consentement|La personne accepte librement le traitement.|Inscription à une newsletter facultative.|
|Contrat|Le traitement est nécessaire à l'exécution d'un contrat ou de mesures précontractuelles demandées par la personne.|Gestion d'une commande en ligne.|
|Obligation légale|Le traitement est imposé par un texte juridique.|Conservation de documents comptables.|
|Intérêts vitaux|Le traitement est nécessaire pour protéger les intérêts vitaux d'une personne.|Intervention en urgence.|
|Mission d'intérêt public|Le traitement est nécessaire à une mission d'intérêt public ou relevant de l'autorité publique.|Gestion administrative par une collectivité.|
|Intérêt légitime|Le traitement est nécessaire aux intérêts légitimes du responsable, sous réserve de ne pas porter une atteinte excessive aux droits des personnes.|Sécurisation des locaux par vidéosurveillance, sous conditions.|

**Point essentiel :**

Le consentement n'est pas obligatoire pour tous les traitements.

Exemple : une boutique en ligne peut traiter les coordonnées nécessaires à la livraison d'une commande sur la base légale du contrat, sans demander un consentement spécifique à cette opération.

Il faut également distinguer :

- Le consentement au traitement des données personnelles.
- Le consentement au dépôt de cookies non essentiels.
- Le consentement à la réception de communications commerciales, qui relève également de règles spécifiques.

# 4. Le consentement et la gestion des cookies

## 4.1. Les conditions du consentement

**Articles 4 et 7 du RGPD**

Le consentement doit être :

- Libre : aucune pression ne doit être exercée sur la personne.
- Spécifique : il doit concerner une finalité déterminée.
- Éclairé : la personne doit disposer des informations nécessaires.
- Univoque : il doit résulter d'une action positive claire.

Le consentement doit pouvoir être retiré aussi facilement qu'il a été donné.

Exemples de pratiques non conformes :

- Case cochée par défaut.
- Consentement obtenu par le silence.
- Refus rendu volontairement difficile.
- Consentement global couvrant des finalités imprécises.

## 4.2. Les cookies et autres traceurs

Les traceurs non strictement nécessaires au fonctionnement du service ou à la fourniture d'un service demandé nécessitent généralement le consentement préalable de l'utilisateur.

L'utilisateur doit pouvoir :

- Accepter les traceurs.
- Refuser les traceurs.
- Personnaliser ses choix.
- Modifier ou retirer son consentement.

**Règle importante de la CNIL :**

Refuser doit être aussi facile qu'accepter.

Exemple : si le bouton « Tout accepter » est accessible en un clic, le refus doit également pouvoir être exprimé aussi simplement.

Les traceurs strictement nécessaires bénéficient d'une exemption de consentement, sous réserve de respecter les conditions applicables.
## 4.3. La preuve du consentement

L'organisation doit être en mesure de démontrer que le consentement a été valablement recueilli.

Il convient notamment de conserver :

- L'identifiant de la personne ou de la session, lorsque cela est pertinent.
- La date et l'heure du consentement.
- Les finalités acceptées.
- La version du texte d'information ou de la bannière.
- Les choix exprimés.
- Les éventuelles modifications ou retraits.

Une empreinte cryptographique peut contribuer à garantir l'intégrité d'un document, mais ne constitue pas à elle seule une preuve suffisante du consentement individuel.

# 5. Les droits des personnes concernées

**Articles 12 à 22 du RGPD**

Les personnes disposent de plusieurs droits concernant leurs données personnelles.

|Droit|Article|Signification|
|---|---|---|
|Droit à l'information|13 et 14|Être informé des traitements réalisés.|
|Droit d'accès|15|Obtenir la confirmation qu'un traitement existe et accéder à ses données.|
|Droit de rectification|16|Faire corriger des données inexactes.|
|Droit à l'effacement|17|Obtenir la suppression de ses données lorsque les conditions sont réunies.|
|Droit à la limitation|18|Obtenir la limitation temporaire de certains traitements.|
|Droit à la portabilité|20|Récupérer certaines données dans un format structuré, couramment utilisé et lisible par machine, et les transmettre à un autre responsable lorsque les conditions sont réunies.|
|Droit d'opposition|21|S'opposer à certains traitements, notamment ceux fondés sur l'intérêt légitime.|
|Droit relatif aux décisions automatisées|22|Ne pas faire l'objet de certaines décisions fondées exclusivement sur un traitement automatisé, sous réserve des exceptions prévues.|
## 5.1. Le délai de réponse

**Article 12 du RGPD**

L'organisation doit répondre à une demande dans un délai maximal d'un mois à compter de sa réception.

Ce délai peut être prolongé de deux mois supplémentaires lorsque la complexité ou le nombre de demandes le justifie.

La personne doit être informée de cette prolongation et des motifs du retard dans le délai initial d'un mois.

L'exercice des droits est en principe gratuit, sauf demandes manifestement infondées ou excessives dans les conditions prévues par le règlement.
## 5.2. Exemple dans une application SLAM

Une application de gestion de clients devrait prévoir les fonctionnalités ou procédures permettant :

- De consulter les données personnelles d'un utilisateur.
- De corriger ses coordonnées.
- De demander la suppression de son compte.
- De récupérer certaines données dans un format exploitable.
- De gérer les préférences de communication.

Attention : le droit à l'effacement n'est pas absolu. Certaines données peuvent devoir être conservées pour respecter une obligation légale ou défendre des droits en justice.

# 6. Les acteurs et les responsabilités

## 6.1. Le responsable du traitement

**Article 4 du RGPD**

Le responsable du traitement est la personne physique ou morale, l'autorité publique ou l'organisme qui détermine les finalités et les moyens du traitement.

Il décide :

- Pourquoi les données sont collectées.
- Quelles données sont nécessaires.
- Comment le traitement est organisé.
- Quels prestataires interviennent.

Exemple : une entreprise qui décide de développer une application de gestion de ses clients est généralement responsable du traitement correspondant.
## 6.2. Le sous-traitant

Le sous-traitant traite des données personnelles pour le compte du responsable de traitement et sur ses instructions.

Exemples :

- Hébergeur informatique.
- Prestataire de maintenance.
- Société de routage des courriels.
- Prestataire assurant la gestion technique d'une application.
    

Le sous-traitant doit notamment :

- Respecter les instructions documentées du responsable.
- Garantir la sécurité des données.
- Préserver la confidentialité.
- Assister le responsable dans le respect de ses obligations.
- Signaler les violations de données dans les meilleurs délais.
- Encadrer le recours à d'autres sous-traitants.
    

**Article 28 :** un contrat écrit doit encadrer la relation entre le responsable du traitement et son sous-traitant.

## 6.3. Le DPO (Délégué à la protection des données)

Le DPO accompagne l'organisation dans sa conformité au RGPD.

Ses principales missions :
- Informer et conseiller l'organisation.
- Contrôler le respect du RGPD.
- Conseiller sur les analyses d'impact.
- Coopérer avec la CNIL.
- Être le point de contact des personnes concernées.
    

La désignation d'un DPO est obligatoire dans les situations prévues à l'article 37, notamment pour certaines autorités publiques, les organismes dont les activités de base impliquent un suivi régulier et systématique à grande échelle ou certains traitements à grande échelle de données sensibles.

# 7. Les documents et obligations documentaires

Un organisme doit être capable de démontrer sa conformité au RGPD.

Les documents suivants sont particulièrement importants.

## 7.1. Le registre des activités de traitement

**Article 30 du RGPD**

Il recense les traitements de données personnelles réalisés par l'organisation.

Il contient notamment :
- Le nom et les coordonnées du responsable du traitement.
- Les finalités du traitement.
- Les catégories de personnes concernées.
- Les catégories de données personnelles.
- Les catégories de destinataires.
- Les éventuels transferts hors de l'Union européenne.
- Les délais prévus pour l'effacement des différentes catégories de données.
- Une description générale des mesures de sécurité, lorsque cela est possible.

Le registre est tenu par le responsable du traitement et, le cas échéant, par le sous-traitant pour les catégories d'activités réalisées pour le compte de ses clients.

L'exception concernant les organismes de moins de 250 salariés est limitée : le registre reste notamment nécessaire lorsque les traitements ne sont pas occasionnels, comportent des risques pour les personnes ou portent sur des catégories particulières de données.

## 7.2. La politique de confidentialité et les mentions d'information

**Articles 12, 13 et 14 du RGPD**

Les personnes doivent recevoir des informations claires sur les traitements qui les concernent.

Les informations comprennent notamment :
- L'identité du responsable du traitement.
- Les coordonnées du DPO, lorsqu'il existe.
- Les finalités.
- Les bases légales.
- Les destinataires des données.
- Les durées de conservation.
- Les droits des personnes.
- Les possibilités de réclamation auprès de la CNIL.
- Les éventuels transferts hors de l'Union européenne.

L'article 13 concerne les données collectées directement auprès de la personne.

L'article 14 concerne notamment les données obtenues indirectement.

## 7.3. Le contrat de sous-traitance

**Article 28 du RGPD**

Le contrat doit notamment définir :

- L'objet du traitement.
- Sa durée.
- Sa nature et ses finalités.
- Les catégories de données.
- Les catégories de personnes concernées.
- Les obligations et droits du responsable du traitement.
- Les obligations du sous-traitant en matière de sécurité, de confidentialité et d'assistance.
## 7.4. L'analyse d'impact relative à la protection des données (AIPD)

**Article 35 du RGPD**

L'AIPD est une étude destinée à identifier et évaluer les risques qu'un traitement peut faire peser sur les droits et libertés des personnes.

Elle est obligatoire lorsqu'un traitement est susceptible d'engendrer un risque élevé.

Elle comprend notamment :
- Une description du traitement.
- Une évaluation de la nécessité et de la proportionnalité du traitement.
- Une évaluation des risques pour les personnes.
- Les mesures envisagées pour réduire ces risques.

Exemples de situations pouvant nécessiter une AIPD :
- Surveillance systématique à grande échelle.
- Traitement à grande échelle de données sensibles.
- Évaluation ou profilage à risque élevé.
- Croisement de données susceptible de présenter des risques importants.

La CNIL publie des listes de traitements pour lesquels une AIPD est requise ou non.
## 7.5. Le registre des violations de données

**Article 33 du RGPD**

L'organisation doit documenter toutes les violations de données personnelles, y compris celles qui ne nécessitent pas de notification à la CNIL.

Le registre doit notamment permettre de retrouver :
- La nature de la violation.
- Les conséquences.
- Les mesures correctives prises.
- Les éléments justifiant les décisions de notification ou de non-notification.

## 7.6. Autres documents utiles

Selon l'activité et les risques de l'organisation, on peut également retrouver :

- Politique de sécurité des systèmes d'information (PSSI).
- Politique de gestion des habilitations.
- Politique de conservation et de suppression des données.
- Procédure de gestion des demandes d'exercice des droits.
- Procédure de gestion des violations de données.
- Politique de gestion des cookies et traceurs.
- Documentation des mesures de sécurité.
- Procédures de sauvegarde et de restauration.
- Documentation des transferts de données hors de l'Union européenne.
    
# 8. La sécurité des données et le Privacy by Design

**Articles 25 et 32 du RGPD**

Le RGPD impose de prendre en compte la protection des données dès la conception des traitements et de mettre en œuvre des mesures techniques et organisationnelles adaptées aux risques.

## 8.1. Privacy by Design

La protection des données doit être intégrée dès la conception d'une application.

Exemples :

- Ne collecter que les données nécessaires.
- Définir les durées de conservation dès la conception.
- Prévoir une gestion des droits des utilisateurs.
- Limiter les accès aux données sensibles.
- Prévoir la suppression des données.
- Séparer les environnements de développement et de production.
## 8.2. Privacy by Default

Les paramètres par défaut doivent garantir que seules les données nécessaires à chaque finalité sont traitées.

Exemples :

- Profil utilisateur privé par défaut.
- Case d'inscription à une newsletter décochée par défaut.
- Collecte de la géolocalisation désactivée par défaut lorsque celle-ci n'est pas nécessaire.
- Accès aux données limité aux personnes habilitées.

## 8.3. Les mesures techniques de protection

### Chiffrement

Le chiffrement rend les données illisibles sans la clé de déchiffrement appropriée.

Exemples :

- HTTPS/TLS pour protéger les communications.
- Chiffrement des sauvegardes.
- Chiffrement des supports de stockage.
- Chiffrement des données sensibles lorsque cela est adapté au risque.

Le RGPD ne prescrit pas un algorithme unique : les mesures doivent être adaptées au contexte et aux risques.
### Hachage des mots de passe

Les mots de passe ne doivent jamais être stockés en clair.

Il faut utiliser des fonctions adaptées au stockage des mots de passe, telles que :

- Argon2id.
- bcrypt.
- scrypt.

Un sel unique doit être associé au hachage de chaque mot de passe.

Attention : SHA-256 seul n'est pas une solution adaptée au stockage des mots de passe.
### Contrôle des accès

- Authentification robuste.
- Gestion des rôles et des permissions.
- Principe du moindre privilège.
- Séparation des comptes administrateurs.
- Révocation des accès devenus inutiles.
### Sécurisation des bases de données

- Requêtes préparées pour éviter les injections SQL.
- Contrôle des droits d'accès.
- Protection des sauvegardes.
- Journalisation des opérations sensibles.
- Suppression des données devenues inutiles.
- Protection des identifiants de connexion.
### Sécurisation des applications

- Validation des données reçues.
- Protection contre les injections SQL.
- Protection contre les attaques XSS.
- Protection contre les CSRF lorsque pertinent.
- Gestion sécurisée des sessions.
- Protection des clés API et secrets applicatifs.
- Mise à jour des dépendances logicielles.

### Journalisation

Les journaux doivent permettre de détecter les accès frauduleux et de retracer les opérations importantes.

Ils doivent être protégés contre les modifications non autorisées.

Il faut éviter d'y enregistrer des informations sensibles inutiles, notamment des mots de passe ou des jetons d'authentification.

Leur durée de conservation doit être définie et justifiée.

# 9. Gestion des violations de données personnelles

**Articles 33 et 34 du RGPD**

Une violation de données personnelles est une atteinte à la sécurité entraînant accidentellement ou illicitement :

- La destruction de données.
- La perte de données.
- L'altération de données.
- La divulgation non autorisée.
- L'accès non autorisé à des données.

Elle peut concerner la confidentialité, l'intégrité ou la disponibilité des données.

Exemples :
- Vol d'une base de données clients.
- Envoi d'un fichier contenant des données personnelles au mauvais destinataire.
- Ransomware ayant chiffré les données d'une organisation.
- Accès non autorisé à un compte administrateur.
- Suppression accidentelle d'une base de données.

## 9.1. Notification à la CNIL

La notification est obligatoire lorsque la violation est susceptible d'engendrer un risque pour les droits et libertés des personnes.

Elle doit être réalisée dans les meilleurs délais et, si possible, dans les 72 heures après que le responsable du traitement en a pris connaissance.

Si ce délai est dépassé, les raisons du retard doivent être communiquées.
## 9.2. Information des personnes concernées

Lorsque la violation est susceptible d'engendrer un risque élevé pour les droits et libertés des personnes, celles-ci doivent être informées dans les meilleurs délais.

Il existe des exceptions, notamment lorsque des mesures rendent les données incompréhensibles pour les personnes non autorisées, comme un chiffrement efficace, sous les conditions prévues par l'article 34.
## 9.3. Tableau récapitulatif

|Niveau de risque|Registre interne|Notification CNIL|Information des personnes|
|---|---|---|---|
|Aucun risque|Oui|Non|Non|
|Risque|Oui|Oui, sous 72 h si possible|Pas nécessairement|
|Risque élevé|Oui|Oui, sous 72 h si possible|Oui, sauf exception prévue|

Le sous-traitant doit informer le responsable du traitement dans les meilleurs délais après avoir pris connaissance d'une violation.

**Attention :** toutes les cyberattaques ne constituent pas automatiquement une violation de données personnelles. Il faut déterminer si des données personnelles ont été affectées.

# 10. Les transferts de données hors de l'Union européenne

**Articles 44 à 49 du RGPD**

Le transfert de données personnelles vers un pays situé hors de l'Espace économique européen est encadré par des règles spécifiques.

Il faut notamment vérifier :

- Si le pays bénéficie d'une décision d'adéquation de la Commission européenne.
- Si des garanties appropriées sont mises en place, par exemple des clauses contractuelles types.
- Si des mesures supplémentaires sont nécessaires pour garantir un niveau de protection adéquat.

Exemples :

- Hébergement de données chez un prestataire situé hors de l'Union européenne.
- Utilisation d'un service cloud dont les données sont transférées à l'étranger.
- Transmission de données à un partenaire commercial situé dans un pays tiers.

La localisation du serveur n'est pas le seul critère : il faut également examiner les accès à distance et les éventuels transferts ultérieurs.

# 11. Mise en application dans un projet de développement SLAM

Le développeur a un rôle important dans la protection des données personnelles.

Il doit intégrer les exigences du RGPD dans la conception, le développement et la maintenance des applications.

## 11.1. Exemple : application de gestion des clients

Une application stocke les informations suivantes :

- Nom.
- Prénom.
- Adresse électronique.
- Numéro de téléphone.
- Adresse postale.
- Historique des commandes.

Le développeur doit se poser plusieurs questions :

|Question|Principe RGPD concerné|
|---|---|
|Pourquoi ces données sont-elles collectées ?|Limitation des finalités|
|Sont-elles toutes nécessaires ?|Minimisation|
|Qui peut les consulter ?|Confidentialité|
|Combien de temps sont-elles conservées ?|Limitation de la conservation|
|Comment l'utilisateur peut-il les corriger ?|Droit de rectification|
|Comment sont-elles protégées ?|Intégrité et confidentialité|
|Comment sont-elles supprimées ?|Droit à l'effacement et limitation de la conservation|

## 11.2. Exemple : inscription d'un utilisateur

Lorsqu'un utilisateur crée un compte, l'application doit notamment :

- Informer l'utilisateur du traitement de ses données.
- Identifier la base légale applicable.
- Ne collecter que les données nécessaires.
- Protéger les identifiants de connexion.
- Sécuriser la transmission des données.
- Limiter les droits d'accès.
- Définir une politique de conservation.

## 11.3. Exemple : suppression d'un compte

La suppression d'un compte doit être prévue dans la conception de l'application.

Il faut notamment :

- Supprimer les données qui ne doivent plus être conservées.
- Examiner les éventuelles obligations légales de conservation.
- Supprimer ou anonymiser les données lorsque cela est approprié.
- Traiter les données présentes dans les systèmes secondaires et les sauvegardes selon une procédure définie.
- Conserver uniquement les éléments nécessaires pour justifier une éventuelle obligation légale.

## 11.4. Exemple : gestion des habilitations

Une application peut comporter plusieurs profils :

- Administrateur.
- Gestionnaire.
- Utilisateur standard.

Chaque profil ne doit accéder qu'aux informations et fonctionnalités nécessaires à ses missions.

Exemple : un utilisateur standard ne doit pas pouvoir consulter les informations personnelles de tous les clients si ses fonctions ne le justifient pas.

# 12. Les articles du RGPD à connaître pour l'épreuve

|Article|Sujet|
|---|---|
|Article 4|Définitions : donnée personnelle, traitement, pseudonymisation, etc.|
|Article 5|Principes fondamentaux du traitement|
|Article 6|Bases légales|
|Article 7|Conditions du consentement|
|Article 9|Catégories particulières de données|
|Article 10|Données relatives aux condamnations pénales|
|Articles 12 à 14|Transparence et information|
|Article 15|Droit d'accès|
|Article 16|Droit de rectification|
|Article 17|Droit à l'effacement|
|Article 18|Droit à la limitation|
|Article 20|Droit à la portabilité|
|Article 21|Droit d'opposition|
|Article 22|Décisions automatisées|
|Article 25|Protection des données dès la conception et par défaut|
|Article 28|Sous-traitant|
|Article 30|Registre des traitements|
|Article 32|Sécurité du traitement|
|Article 33|Notification des violations à l'autorité de contrôle|
|Article 34|Communication des violations aux personnes concernées|
|Article 35|Analyse d'impact (AIPD)|
|Article 37|Désignation du DPO|
|Articles 44 à 49|Transferts de données vers des pays tiers|

# 13. Les erreurs à éviter à l'examen

- Affirmer que toutes les données personnelles sont des données sensibles.
- Affirmer que tous les traitements nécessitent le consentement.
- Confondre anonymisation et pseudonymisation.
- Affirmer qu'une entreprise doit obligatoirement réaliser une AIPD pour chaque traitement.
- Affirmer que toutes les violations doivent être notifiées à la CNIL.
- Confondre responsable du traitement et sous-traitant.
- Affirmer que les données doivent toujours être supprimées immédiatement lorsqu'un utilisateur ferme son compte.
- Affirmer que le chiffrement suffit à garantir la conformité au RGPD.
- Affirmer que le délai de réponse aux demandes des personnes est toujours limité à un mois sans possibilité de prolongation.
- Confondre le consentement aux cookies et la base légale de l'ensemble des traitements réalisés par une application.
    
# 14. Méthode pour répondre à une question RGPD dans une étude de cas

Lorsqu'une question porte sur la protection des données personnelles, il est recommandé de suivre une méthode en quatre étapes.

**Étape 1 – Identifier le problème**

Exemple : une application collecte la date de naissance, l'adresse et le numéro de téléphone de tous ses utilisateurs.

**Étape 2 – Identifier le principe ou l'obligation concernée**

Exemple : le principe de minimisation prévu à l'article 5 du RGPD.

**Étape 3 – Justifier le problème**

Exemple : la date de naissance complète n'est pas nécessairement utile au fonctionnement de l'application.

**Étape 4 – Proposer une solution**

Exemple : supprimer cette donnée si elle n'est pas nécessaire ou ne conserver que l'information strictement utile à la finalité.

Une bonne réponse doit donc comporter :

- Le constat.
- La règle juridique.
- La justification.
- La mesure corrective.
    
# 15. Ressources documentaires à connaître

Les étudiants doivent savoir identifier et consulter les principales ressources officielles.

1. **RGPD – Texte officiel européen**
    
    - Règlement (UE) 2016/679.
        
    - [https://eur-lex.europa.eu/eli/reg/2016/679/oj](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
        
2. **CNIL – Comprendre le RGPD**
    
    - Principes, droits, obligations et démarches.
        
    - [https://www.cnil.fr/](https://www.cnil.fr/)
        
3. **CNIL – Guide de la sécurité des données personnelles**
    
    - Mesures de sécurité, contrôle des accès, journalisation, sauvegardes et gestion des incidents.
        
    - [https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles)
        
4. **CNIL – Les cookies et autres traceurs**
    
    - Règles relatives au consentement et aux traceurs.
        
    - [https://www.cnil.fr/fr/cookies-et-autres-traceurs](https://www.cnil.fr/fr/cookies-et-autres-traceurs)
        
5. **ANSSI – Guide d'hygiène informatique**
    
    - Bonnes pratiques de sécurité des systèmes d'information.
        
    - [https://cyber.gouv.fr/](https://cyber.gouv.fr/)
        
6. **OWASP – Top 10**
    
    - Principales catégories de risques de sécurité applicative.
        
    - [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)
        
7. **Légifrance – Référentiel officiel du BTS SIO**
    
    - Référentiel de compétences et définition de l'épreuve E7.
        
    - [https://www.legifrance.gouv.fr/loda/id/JORFTEXT000038529532/](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000038529532/)
        
# À RETENIR POUR L'ÉPREUVE

Le RGPD repose sur un principe fondamental : les données personnelles doivent être collectées et utilisées de manière licite, loyale, transparente et sécurisée.

Pour un développeur SLAM, cela signifie que la protection des données ne doit pas être ajoutée à la fin du projet. Elle doit être intégrée dès la conception de l'application, dans les choix de développement, la gestion des accès, la conservation des données et les mécanismes de sécurité.

**Les cinq réflexes à avoir dans une étude de cas :**

1. Identifier les données personnelles traitées.
2. Vérifier la finalité et la base légale du traitement.
3. Vérifier les droits des personnes et les obligations d'information.
4. Proposer des mesures techniques et organisationnelles adaptées.
5. Identifier les documents et procédures permettant de démontrer la conformité.