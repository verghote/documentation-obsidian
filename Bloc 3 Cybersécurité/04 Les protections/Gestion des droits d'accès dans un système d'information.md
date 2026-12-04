## 1. Introduction

### 1.1. Contexte et objectifs

Dans un système d'information (SI), la sécurité des données repose notamment sur la maîtrise des droits d'accès aux ressources informatiques.

Chaque utilisateur doit pouvoir accéder uniquement aux applications, aux fonctionnalités et aux données nécessaires à l'exercice de ses missions.

La gestion des droits d'accès poursuit plusieurs objectifs :

- Garantir la confidentialité des informations.
- Préserver l'intégrité des données.
- Assurer la disponibilité des ressources.
- Empêcher les accès non autorisés.
- Garantir la traçabilité des opérations réalisées.
- Respecter les obligations réglementaires et les politiques de sécurité de l'organisation.

Cette gestion doit respecter le principe du moindre privilège : chaque utilisateur dispose uniquement des autorisations nécessaires à ses fonctions, pour une durée adaptée à son besoin.

### 1.2. Authentification et autorisation

Il est important de distinguer deux notions complémentaires.

**L'authentification : qui êtes-vous ?**

Elle permet de vérifier l'identité d'un utilisateur ou d'un système.

Elle peut s'appuyer sur :

- Un identifiant et un mot de passe.
- Une authentification multifacteur (MFA).
- Un certificat numérique.
- Un fournisseur d'identité (SSO, Active Directory, LDAP, etc.).

**L'autorisation : que pouvez-vous faire ?**

Elle détermine les ressources auxquelles l'utilisateur peut accéder et les opérations qu'il peut effectuer.

Exemples :

- Consulter une application.
- Créer un dossier.
- Modifier une fiche utilisateur.
- Supprimer un enregistrement.
- Administrer les habilitations d'autres utilisateurs.

Un utilisateur peut donc être correctement authentifié sans pour autant être autorisé à accéder à toutes les fonctionnalités du système.

### 1.3. Les deux principaux niveaux de gestion des droits

La gestion des autorisations peut être réalisée à différents niveaux :

- **Au niveau du SGBD** : le système de gestion de base de données contrôle directement les opérations autorisées sur les bases, les tables et les autres objets.
- **Au niveau applicatif** : l'application contrôle les accès en fonction des utilisateurs, des rôles et des permissions enregistrés dans ses propres tables.

Ces deux approches ne sont pas incompatibles. Leur combinaison permet généralement d'obtenir un niveau de sécurité supérieur.

## 2. Les modèles de gestion des droits d'accès

Plusieurs modèles permettent de structurer les autorisations dans un système d'information.

### 2.1. Gestion individuelle des droits (DAC)

Le modèle DAC (_Discretionary Access Control_) repose sur l'attribution directe de permissions à un utilisateur ou à un propriétaire de ressource.

Exemple :

Un utilisateur dispose directement des droits suivants :

- Consultation d'un dossier.
- Modification d'un document.
- Suppression d'un fichier.

Cette approche est simple pour un petit nombre d'utilisateurs et de ressources.

En revanche, elle devient rapidement difficile à administrer lorsque le nombre d'utilisateurs augmente.

Elle peut également entraîner une multiplication des permissions individuelles et rendre les audits plus complexes.

### 2.2. Gestion par rôles (RBAC)

Le modèle RBAC (_Role-Based Access Control_) est l'un des modèles les plus utilisés dans les systèmes d'information.

Le principe consiste à attribuer des droits à des rôles, puis à associer les utilisateurs à ces rôles.

Un utilisateur hérite ainsi des permissions correspondant aux rôles qui lui sont attribués.

Exemple :

|Rôle|Permissions|
|---|---|
|Consultation|Consulter les informations|
|Gestionnaire|Consulter et modifier les informations|
|Administrateur|Consulter, modifier et administrer|
|Superviseur|Consulter et valider certaines opérations|

L'intérêt de ce modèle est de centraliser la gestion des autorisations.

Lorsqu'un utilisateur change de fonction, il suffit généralement de modifier ses rôles plutôt que de reprendre individuellement toutes ses permissions.

**Exemple de fonctionnement :**

Utilisateur → Rôle → Permissions → Ressources

Un utilisateur peut disposer de plusieurs rôles, et un rôle peut être attribué à plusieurs utilisateurs.

Ce modèle est particulièrement adapté aux applications métiers.

### 2.3. Gestion par attributs (ABAC)

Le modèle ABAC (_Attribute-Based Access Control_) permet de prendre une décision d'autorisation en fonction de plusieurs attributs.

Ces attributs peuvent concerner :

- L'utilisateur : service, fonction, établissement, niveau de responsabilité.
- La ressource : type de document, niveau de confidentialité, propriétaire.
- L'environnement : adresse IP, localisation, heure de connexion.
- Le contexte : état d'un dossier, opération demandée, situation particulière.

Exemple :

Un responsable peut consulter les dossiers uniquement lorsque ceux-ci appartiennent à son service.

L'autorisation ne dépend donc pas uniquement de son rôle, mais également du contexte et des caractéristiques de la ressource.

Ce modèle est particulièrement intéressant lorsque les règles d'accès sont complexes et dépendent de l'organisation interne.

### 2.4. Comparaison des modèles

|Modèle|Principe|Utilisation|
|---|---|---|
|DAC|Droits attribués individuellement|Partage de ressources|
|RBAC|Droits associés à des rôles|Applications métiers|
|ABAC|Droits déterminés par des attributs et des règles|Environnements complexes|

Dans la pratique, ces modèles peuvent être combinés.

Par exemple, un utilisateur peut disposer du rôle « Gestionnaire », mais ne pouvoir modifier que les dossiers de son service.

## 3. Gestion des droits au niveau du SGBD

### 3.1. Principe de fonctionnement

Dans ce modèle, chaque utilisateur ou application dispose d'un compte de connexion auprès du SGBD.

Les autorisations sont directement administrées par le système de gestion de base de données.

Le SGBD contrôle les opérations autorisées sur les différents objets :

- Bases de données.
- Tables.
- Vues.
- Procédures stockées.
- Fonctions.

Les principaux privilèges SQL sont notamment :

- SELECT : consultation.
- INSERT : insertion.
- UPDATE : modification.
- DELETE : suppression.
- EXECUTE : exécution de procédures ou fonctions.
- CREATE : création d'objets.
- ALTER : modification de structures.
- DROP : suppression d'objets.

Les privilèges disponibles et leur portée dépendent du SGBD utilisé.

### 3.2. Utilisation des rôles

Les SGBD permettent généralement de regrouper plusieurs privilèges dans des rôles.

Exemple sous MySQL :

sql

```
CREATE ROLE role_lecture;

GRANT SELECT ON gestion.*
TO role_lecture;

CREATE USER 'alice'@'localhost'
IDENTIFIED BY 'MotDePasseFort';

GRANT role_lecture
TO 'alice'@'localhost';

SET DEFAULT ROLE role_lecture
TO 'alice'@'localhost';
```

Dans cet exemple, l'utilisateur Alice dispose des droits de consultation sur les objets de la base `gestion`.

### 3.3. Avantages

- Contrôle des accès directement par le SGBD.
- Application des permissions indépendamment du code applicatif.
- Possibilité de limiter précisément les privilèges.
- Traçabilité des connexions et des opérations selon les mécanismes d'audit disponibles.
- Protection supplémentaire en cas de contournement de certaines règles applicatives.

### 3.4. Inconvénients

- Administration plus complexe lorsque le nombre d'utilisateurs est important.
- Gestion des comptes et des mots de passe supplémentaires.
- Difficulté à associer directement les comptes techniques aux utilisateurs métiers.
- Gestion moins souple des habilitations temporaires et des règles métier complexes.
- Dans les applications web, l'utilisation d'un compte individuel par utilisateur peut être difficile à concilier avec les pools de connexions.

**Précision importante :**

Un pool de connexions n'impose pas techniquement l'utilisation d'un compte unique. Il est néanmoins fréquent qu'une application web utilise un compte technique commun pour ses connexions au SGBD.

Dans ce cas, le SGBD identifie principalement le compte technique et non l'utilisateur métier à l'origine de chaque opération.

## 4. Gestion des droits au niveau applicatif (RBAC)

### 4.1. Principe de fonctionnement

Dans ce modèle, les utilisateurs ne se connectent pas directement au SGBD.

L'application utilise un ou plusieurs comptes techniques pour accéder aux données.

Les droits sont enregistrés dans des tables applicatives et les contrôles d'autorisation sont réalisés par le code de l'application.

L'utilisateur s'authentifie auprès de l'application, puis celle-ci vérifie les autorisations associées à son identité.

Le fonctionnement général est le suivant :

1. L'utilisateur s'authentifie.
2. L'application identifie son compte.
3. Elle récupère ses rôles et ses habilitations.
4. Elle vérifie les permissions nécessaires à l'opération demandée.
5. Elle autorise ou refuse l'opération.

### 4.2. Organisation des tables

Une architecture RBAC peut s'appuyer sur les tables suivantes.

**Table UTILISATEUR**

Contient les informations relatives aux utilisateurs.

|Champ|Description|
|---|---|
|idUtilisateur|Identifiant de l'utilisateur|
|nom|Nom de l'utilisateur|
|prenom|Prénom|
|actif|Indique si le compte est actif|

**Table APPLICATION**

Référence les applications du système d'information.

|Champ|Description|
|---|---|
|idAppli|Identifiant de l'application|
|nomAppli|Nom de l'application|
|description|Description de l'application|

**Table ROLE**

Contient les rôles disponibles dans les applications.

|Champ|Description|
|---|---|
|idRole|Identifiant du rôle|
|nomRole|Nom du rôle|
|description|Description du rôle|
|idAppli|Application concernée|

**Table PERMISSION**

Définit les opérations autorisées.

|Champ|Description|
|---|---|
|idPermission|Identifiant de la permission|
|nomPermission|Nom de la permission|
|description|Description de la permission|

Exemples de permissions :

- consulter
- créer
- modifier
- supprimer
- valider
- administrer

**Table ROLE_PERMISSION**

Associe les permissions aux rôles.

|Champ|Description|
|---|---|
|idRole|Identifiant du rôle|
|idPermission|Identifiant de la permission|

**Table UTILISATEUR_ROLE**

Associe les utilisateurs aux rôles.

|Champ|Description|
|---|---|
|idUtilisateur|Identifiant de l'utilisateur|
|idRole|Identifiant du rôle|
|dateDebut|Date de début de validité|
|dateFin|Date de fin de validité éventuelle|

Cette organisation permet de gérer les habilitations sans modifier le code de l'application à chaque changement d'utilisateur ou de fonction.

### 4.3. Gestion des habilitations actives et historiques

Dans certains systèmes, il est nécessaire de conserver un historique des habilitations.

On peut alors distinguer deux tables :

**ESTHABILITE**

Contient uniquement les habilitations actuellement actives.

**ESTHABILITEHISTORIQUE**

Conserve les anciennes habilitations, avec leurs dates de validité.

Exemple :

|Matricule|Application|Rôle|Début|Fin|
|---|---|---|---|---|
|125|Gestion|Consultation|01/01/2025|01/06/2025|
|125|Gestion|Gestionnaire|01/06/2025|En cours|

Cette organisation permet de connaître les droits actuellement attribués à un utilisateur et de retrouver les habilitations dont il a disposé dans le passé.

Il est recommandé de conserver les informations historiques de manière contrôlée et de limiter leur modification ou leur suppression.

### 4.4. Avantages

- Gestion centralisée des utilisateurs et des rôles.
- Administration simplifiée pour un grand nombre d'utilisateurs.
- Adaptation facile aux changements organisationnels.
- Gestion des habilitations temporaires.
- Possibilité de conserver un historique des attributions.
- Bonne intégration avec les applications web, les API et les architectures cloud.

### 4.5. Inconvénients

- La sécurité dépend en partie de la qualité du code applicatif.
- Une vérification d'autorisation oubliée peut permettre un accès non autorisé.
- Une faille applicative peut permettre de contourner les contrôles.
- Le compte technique du SGBD peut disposer de privilèges excessifs.
- La traçabilité est plus complexe si l'identité de l'utilisateur métier n'est pas conservée dans les journaux.

## 5. Comparaison des deux approches

|Critère|Gestion SGBD|Gestion applicative|
|---|---|---|
|Identification|Compte de base de données|Compte utilisateur applicatif|
|Gestion des droits|Privilèges SQL|Tables de permissions|
|Administration|Par le SGBD|Par l'application|
|Souplesse métier|Limitée|Élevée|
|Gestion de milliers d'utilisateurs|Plus contraignante|Adaptée|
|Pool de connexions|Gestion plus complexe selon l'architecture|Naturelle avec un compte technique|
|Contrôle des données|Directement par le SGBD|Par le code applicatif|
|Traçabilité|Identité du compte DB|Identité métier si journalisée|
|Risque principal|Compte DB trop privilégié|Contrôle applicatif incomplet|

Les deux approches répondent à des besoins différents et ne doivent pas être considérées comme concurrentes.

## 6. Architecture recommandée : combinaison des deux approches

Pour une application métier, il est généralement recommandé de combiner la gestion des droits applicatifs et les mécanismes de sécurité du SGBD.

### 6.1. Principe

L'application gère les habilitations métiers :

- Utilisateurs.
- Applications.
- Rôles.
- Permissions.
- Dates de validité.
- Historique des habilitations.

Le SGBD protège les données et les objets techniques :

- Accès limité aux bases nécessaires.
- Privilèges SQL réduits.
- Comptes techniques distincts selon les besoins.
- Accès restreint aux opérations d'administration.

### 6.2. Exemple d'architecture

Un utilisateur souhaite modifier une information dans une application.

Le traitement est le suivant :

1. L'utilisateur s'authentifie auprès de l'application.
2. L'application récupère son identité.
3. Elle consulte ses habilitations.
4. Elle vérifie qu'il possède le rôle et la permission nécessaires.
5. Elle vérifie également les éventuelles règles métier (service, périmètre, propriété des données).
6. Si l'accès est autorisé, l'application effectue la requête SQL.
7. Le SGBD vérifie que le compte technique dispose des privilèges nécessaires.
8. L'opération est enregistrée dans les journaux d'audit.

Cette architecture apporte plusieurs niveaux de contrôle.

### 6.3. Gestion du compte technique

Le compte utilisé par l'application pour se connecter au SGBD doit respecter le principe du moindre privilège.

Il ne doit pas disposer de droits d'administration s'ils ne sont pas nécessaires.

Il convient notamment de :

- Limiter son accès aux bases et objets indispensables.
- Éviter les privilèges globaux inutiles.
- Interdire les opérations de modification de structure si elles ne sont pas nécessaires.
- Ne pas utiliser le compte root dans l'application.
- Protéger les identifiants de connexion.
- Séparer les comptes selon les applications ou les environnements lorsque cela est pertinent.

## 7. Cycle de vie des habilitations

La gestion des droits ne se limite pas à leur attribution initiale. Elle doit être organisée tout au long du cycle de vie d'un utilisateur.

### 7.1. Demande d'habilitation

Toute demande doit être formalisée.

Elle doit préciser :

- L'identité de l'utilisateur.
- L'application concernée.
- Le rôle ou les permissions demandés.
- Le motif de la demande.
- La durée éventuelle de l'habilitation.
- Le responsable demandeur.

### 7.2. Validation

L'attribution d'un droit doit être validée par une personne habilitée.

Selon l'organisation, cette validation peut être réalisée par :

- Le responsable hiérarchique.
- Le responsable de l'application.
- Le propriétaire métier de la donnée.
- Le responsable de la sécurité du SI.

Les droits sensibles doivent faire l'objet d'une validation renforcée.

### 7.3. Attribution

Après validation, les droits sont attribués à l'utilisateur.

L'attribution doit être enregistrée avec :

- La date de début.
- La date de fin, si elle est connue.
- Le rôle attribué.
- L'identité de la personne ayant effectué l'attribution.
- Le motif de l'attribution.

### 7.4. Modification

Lorsqu'un utilisateur change de fonction ou de service, ses habilitations doivent être réévaluées.

Les droits devenus inutiles doivent être supprimés.

Les nouveaux droits doivent faire l'objet d'une validation adaptée.

### 7.5. Révocation

Les habilitations doivent être retirées notamment dans les situations suivantes :

- Départ d'un collaborateur.
- Fin d'une mission.
- Changement de fonction.
- Fin d'un contrat.
- Détection d'un accès anormal.
- Expiration d'une habilitation temporaire.

La révocation doit intervenir dans un délai adapté au niveau de risque.

### 7.6. Révision périodique

Il est nécessaire de vérifier régulièrement que les droits attribués restent justifiés.

Cette revue doit notamment permettre d'identifier :

- Les utilisateurs inactifs.
- Les habilitations devenues inutiles.
- Les comptes disposant de privilèges excessifs.
- Les utilisateurs cumulant des rôles incompatibles.
- Les habilitations temporaires arrivées à expiration.

## 8. Bonnes pratiques de sécurité

### 8.1. Principe du moindre privilège

Ne jamais attribuer plus de droits que nécessaire.

Un utilisateur ayant uniquement besoin de consulter des informations ne doit pas disposer des permissions de modification ou de suppression.

### 8.2. Refus par défaut

Toute opération doit être interdite par défaut.

L'accès n'est accordé que si une autorisation explicite est présente et valide.

L'absence d'information sur un droit ne doit jamais être interprétée comme une autorisation.

### 8.3. Vérification côté serveur

Les contrôles d'autorisation doivent être effectués côté serveur.

Il ne faut jamais se fier uniquement :

- À l'affichage ou au masquage d'un bouton.
- Aux informations transmises par le navigateur.
- À un identifiant ou à un rôle déclaré librement par le client.

Chaque opération sensible doit être contrôlée avant son exécution.

### 8.4. Séparation des responsabilités

Il est recommandé de séparer les fonctions sensibles.

Par exemple :

- Un utilisateur peut demander une habilitation.
- Un responsable peut la valider.
- Un administrateur peut l'attribuer.
- Un auditeur peut vérifier son existence et sa justification.

Une même personne ne devrait pas pouvoir effectuer toutes les opérations sensibles sans contrôle lorsque cela présente un risque.

### 8.5. Gestion des comptes techniques

Les comptes techniques doivent être :

- Identifiés.
- Documentés.
- Protégés.
- Limités aux besoins réels.
- Régulièrement contrôlés.

Les mots de passe et secrets techniques ne doivent jamais être stockés en clair dans le code source.

### 8.6. Sécurité des mots de passe

Pour les mots de passe utilisateurs :

- Utiliser un mécanisme de hachage adapté aux mots de passe, comme Argon2id ou bcrypt.
- Ne jamais stocker les mots de passe en clair.
- Mettre en place une politique d'authentification adaptée aux risques.
- Activer une authentification multifacteur pour les accès sensibles.
- Prévoir une procédure de réinitialisation sécurisée.

### 8.7. Sécurisation des communications

Les échanges entre les utilisateurs, les applications et les serveurs doivent être protégés.

L'utilisation de TLS permet notamment de protéger les informations transmises contre l'interception et la modification.

### 8.8. Protection contre les injections SQL

Les applications doivent utiliser des requêtes préparées et des paramètres liés.

Les données fournies par les utilisateurs ne doivent jamais être intégrées directement dans une instruction SQL construite par concaténation.

### 8.9. Gestion des environnements

Il est recommandé de séparer les environnements :

- Développement.
- Recette.
- Préproduction.
- Production.

Les comptes, les mots de passe et les droits doivent être adaptés à chaque environnement.

## 9. Traçabilité et audit des accès

La traçabilité permet de reconstituer les opérations réalisées dans le système d'information.

Elle constitue un élément essentiel pour détecter les comportements anormaux et analyser les incidents de sécurité.

### 9.1. Informations à journaliser

Pour les opérations sensibles, il est recommandé de conserver :

- L'identifiant de l'utilisateur.
- L'application concernée.
- La date et l'heure.
- L'action réalisée.
- La ressource concernée.
- Le résultat de l'opération.
- L'identité de l'administrateur en cas de modification des habilitations.

Pour les opérations de modification, il peut être utile de conserver les anciennes et les nouvelles valeurs, en évitant toutefois de journaliser des données sensibles inutiles.

### 9.2. Journalisation des habilitations

Toute attribution, modification ou suppression d'une habilitation devrait être tracée.

Exemple :

|Date|Utilisateur concerné|Application|Action|Auteur|
|---|---|---|---|---|
|01/06/2026|125|Gestion|Attribution du rôle Gestionnaire|Admin01|
|15/07/2026|125|Gestion|Retrait du rôle Gestionnaire|Admin02|

### 9.3. Protection des journaux

Les journaux doivent être protégés contre :

- La modification non autorisée.
- La suppression.
- L'accès par des personnes non habilitées.

Ils doivent être conservés pendant une durée définie en fonction des obligations réglementaires, des besoins opérationnels et de la politique de sécurité.

Il est également recommandé de centraliser les journaux lorsque cela est possible.

## 10. Risques liés à une mauvaise gestion des droits

Une gestion insuffisante des habilitations peut entraîner plusieurs types de risques.

### 10.1. Accès non autorisé aux données

Un utilisateur peut consulter des informations confidentielles qui ne relèvent pas de ses missions.

### 10.2. Modification ou suppression de données

Des permissions excessives peuvent permettre la modification ou la suppression accidentelle ou volontaire de données.

### 10.3. Accumulation des droits

Au fil du temps, un utilisateur peut conserver des habilitations devenues inutiles à la suite de changements de fonction.

Ce phénomène est parfois appelé _accumulation de privilèges_.

### 10.4. Compromission d'un compte technique

Un compte technique trop privilégié peut permettre à un attaquant d'accéder à une part importante du système d'information si ses identifiants sont compromis.

### 10.5. Défaut de traçabilité

Si les opérations ne sont pas correctement journalisées, il peut devenir impossible de déterminer qui a réalisé une action ou dans quelles circonstances.

### 10.6. Fuites de données

Les incidents de sécurité ne résultent pas uniquement d'une mauvaise gestion des droits.

Ils peuvent également provenir :

- De sauvegardes non protégées.
- De stockages cloud mal configurés.
- De vulnérabilités applicatives.
- De comptes administrateurs compromis.
- De mots de passe faibles ou réutilisés.
- De mauvaises configurations réseau.
- De défauts de chiffrement.

La sécurité doit donc être envisagée de manière globale et ne pas reposer uniquement sur le système de gestion des habilitations.

## 11. Recommandations et synthèse

Pour un système d'information comprenant plusieurs applications métiers et un nombre important d'utilisateurs, l'approche recommandée est généralement une gestion centralisée des habilitations au niveau applicatif, complétée par les mécanismes de sécurité natifs des SGBD.

Les principales recommandations sont les suivantes :

1. Centraliser autant que possible la gestion des utilisateurs et des rôles.
2. Privilégier une organisation des droits fondée sur le modèle RBAC.
3. Utiliser ABAC lorsque des règles métier ou contextuelles supplémentaires sont nécessaires.
4. Appliquer systématiquement le principe du moindre privilège.
5. Interdire les accès par défaut en l'absence d'autorisation explicite.
6. Limiter les privilèges des comptes techniques.
7. Vérifier les autorisations côté serveur pour chaque opération sensible.
8. Conserver un historique des habilitations.
9. Journaliser les opérations sensibles et les modifications de droits.
10. Organiser des campagnes régulières de revue des habilitations.
11. Révoquer rapidement les droits devenus inutiles.
12. Séparer les responsabilités liées à la demande, à la validation et à l'administration des droits.

**Conclusion**

La gestion des droits d'accès constitue un élément fondamental de la sécurité d'un système d'information.

Elle ne doit pas être considérée comme une simple attribution de permissions, mais comme un processus continu comprenant l'identification des utilisateurs, la définition des rôles, l'attribution des habilitations, leur contrôle et leur révocation.

La combinaison d'une gestion applicative des habilitations et des mécanismes de sécurité du SGBD permet de mettre en place une défense en profondeur, adaptée aux besoins des organisations et aux enjeux de protection des données.