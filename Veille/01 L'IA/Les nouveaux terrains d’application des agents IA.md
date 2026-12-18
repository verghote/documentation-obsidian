## 1. Introduction : de l'assistant conversationnel à l'agent IA

Les premiers assistants conversationnels basés sur l'intelligence artificielle générative étaient principalement conçus pour répondre à des questions, produire du texte, expliquer des notions ou générer du code.

Une nouvelle évolution est en cours : les **agents IA (AI Agents)**.

Un agent IA ne se contente plus de produire une réponse. Il peut recevoir un objectif, analyser une situation, planifier plusieurs étapes, utiliser des outils externes, consulter des données et exécuter certaines actions.

Il devient ainsi une interface intelligente entre l'utilisateur et les services numériques qu'il utilise quotidiennement.

### 1.1. Différence entre chatbot, copilote et agent IA

|Type de solution|Fonctionnement|Exemple|
|---|---|---|
|Chatbot classique|Répond à des questions à partir de scénarios prédéfinis|Assistant FAQ|
|Assistant IA génératif|Comprend une demande et génère une réponse|ChatGPT|
|Copilote IA|Accompagne l'utilisateur dans une tâche|Aide à la rédaction dans un logiciel|
|Agent IA|Planifie et exécute plusieurs actions en utilisant des outils|Analyse des dépenses bancaires et création d'un budget|
|Système multi-agents|Plusieurs agents spécialisés collaborent|Un agent recherche, un autre analyse et un troisième vérifie|

La distinction n'est pas toujours absolue : un assistant peut intégrer certaines capacités agentiques sans être entièrement autonome.

### 1.2. Comment fonctionne un agent IA ?

Un agent peut s'appuyer sur plusieurs composants :

- **Un modèle de langage (LLM)** : interprétation des demandes et raisonnement.
- **Des instructions** : rôle, objectifs, contraintes et règles de fonctionnement.
- **Une mémoire ou un contexte** : conservation des informations utiles à la tâche.
- **Des outils (Tools)** : accès à des API, bases de données, applications ou services externes.
- **Un mécanisme de planification** : décomposition d'un objectif en plusieurs étapes.
- **Un système de contrôle** : validation des actions, gestion des erreurs et supervision humaine.
    

Exemple de fonctionnement :

1. L'utilisateur demande une analyse de ses dépenses.
2. L'agent identifie les données nécessaires.
3. Il interroge un service bancaire autorisé.
4. Il classe les transactions.
5. Il calcule les dépenses par catégorie.
6. Il génère une synthèse et des recommandations.
7. Il présente les résultats à l'utilisateur.

L'agent peut donc orchestrer plusieurs services numériques pour réaliser une tâche complète.

## 2. Les nouveaux domaines d'application

## 2.1. Finance personnelle et services bancaires

**Objectif : transformer l'assistant IA en conseiller financier personnel.**

Les assistants IA commencent à se connecter aux données financières de leurs utilisateurs pour leur permettre de comprendre et de gérer leur budget en langage naturel.

### Exemples d'utilisation

- Analyse des dépenses mensuelles.
- Identification des abonnements récurrents.
- Catégorisation des transactions.
- Prévision du solde bancaire.
- Détection de dépenses inhabituelles.
- Construction d'un budget prévisionnel.
- Comparaison des dépenses entre plusieurs périodes.

### Exemple concret : Perplexity Personal CFO

En novembre 2026, Perplexity a annoncé le déploiement de Personal CFO dans 17 pays européens, dont la France, avec l'infrastructure de connexion bancaire de Plaid.

L'utilisateur peut poser des questions telles que :

- Combien ai-je dépensé en restauration le mois dernier ?
- Quels sont mes abonnements récurrents ?
- Combien représentent mes dépenses de transport sur une année ?
- Mon solde risque-t-il de passer sous un certain seuil ?

Le service exploite les transactions bancaires autorisées par l'utilisateur pour produire des réponses et des outils de suivi budgétaire.

L'accès annoncé est en lecture seule : l'agent peut consulter les informations, mais pas effectuer de virements.

### Enjeux techniques

- Connexion à des API bancaires.
- Authentification et autorisation des accès.
    
- Agrégation et catégorisation des transactions.
- Traitement de données financières personnelles.
- Actualisation des données.
- Gestion des droits d'accès.

### Enjeux de sécurité et de conformité

Les données bancaires sont particulièrement sensibles dans la pratique, même si elles ne constituent pas automatiquement une catégorie particulière de données au sens de l'article 9 du RGPD.

Il faut notamment contrôler :

- Les autorisations accordées à l'agent.
- La durée de conservation des données.
- La sécurité des connexions API.
- La traçabilité des consultations.
- La transmission éventuelle des données à des prestataires.
- La possibilité de révoquer les accès.
    

**Point important :** un agent capable de consulter un compte bancaire ne doit pas nécessairement disposer du droit d'effectuer des opérations financières.

La séparation entre consultation et exécution constitue une mesure de réduction du risque.

## 2.2. Santé et médecine

**Objectif : assister les patients et les professionnels de santé dans l'analyse et le suivi médical.**

Les agents IA peuvent intervenir dans plusieurs étapes du parcours de soins.
### Exemples d'utilisation

- Préparation d'une consultation médicale.
- Synthèse d'un dossier médical.
- Recherche d'informations dans des documents médicaux.
- Aide à la prise de rendez-vous.
- Suivi de traitements.
- Analyse de données issues d'objets connectés.
- Assistance administrative aux professionnels de santé.
- Aide à la rédaction de comptes rendus.

### Exemple de scénario

Un patient autorise un assistant à consulter certaines informations de son dossier médical.

Il lui demande de préparer une synthèse pour son prochain rendez-vous.

L'agent peut :

1. Consulter les documents autorisés.
2. Extraire les dates et informations importantes.
3. Organiser les traitements mentionnés.
4. Identifier les questions que le patient souhaite poser.
5. Générer une synthèse à présenter au médecin.

### Enjeux

- Confidentialité des données médicales.
- Contrôle des habilitations.
- Fiabilité des informations.
- Risque d'hallucination.
- Responsabilité médicale.
- Traçabilité des recommandations.
- Respect du secret médical.
    

**Limite majeure :** un agent conversationnel ne doit pas être considéré comme un professionnel de santé. Une décision médicale nécessite un cadre adapté et, selon le cas, une validation par un professionnel compétent.

## 2.3. Développement logiciel et maintenance informatique

**Objectif : automatiser certaines étapes du cycle de développement logiciel.**

Les agents IA sont particulièrement présents dans le développement informatique.

Ils peuvent intervenir au-delà de la simple génération de code.
### Exemples d'utilisation

- Analyse d'un besoin fonctionnel.
- Génération de code.
- Création de tests unitaires.
- Recherche de bugs.
- Correction de défauts.
- Analyse de vulnérabilités.
- Documentation technique.
- Refactorisation.
- Analyse de demandes dans un gestionnaire de tickets.
- Préparation de modifications dans un dépôt Git.

### Exemple de scénario

Un développeur demande à un agent de corriger un défaut dans une application web.

L'agent peut :

1. Analyser le ticket.
2. Explorer le dépôt de code.
3. Identifier les fichiers concernés.
4. Proposer une modification.
5. Générer ou adapter les tests.
6. Exécuter les tests disponibles.
7. Présenter les modifications au développeur.
8. Préparer une pull request.

### Outils et technologies

- Git et GitHub.
- API de gestion de tickets.
- Environnements de développement.
- Frameworks de test.
- Outils d'analyse statique.
- API de modèles de langage.

### Enjeux

- Qualité du code généré.
- Introduction de vulnérabilités.
- Dépendances logicielles non maîtrisées.
- Exposition de secrets dans les prompts.
- Respect des conventions du projet.
- Validation humaine des modifications.

Un agent ne doit pas disposer automatiquement d'un accès en écriture à la branche principale ou aux environnements de production.

## 2.4. Commerce, distribution et e-commerce

**Objectif : transformer l'expérience d'achat en une interaction personnalisée.**

Les agents IA peuvent accompagner un consommateur tout au long de son parcours d'achat.
### Exemples d'utilisation

- Recherche de produits.
- Comparaison de prix.
- Analyse des caractéristiques techniques.
- Vérification des disponibilités.
- Recommandations personnalisées.
- Suivi des commandes.
- Gestion des retours.
- Assistance après-vente.

### Exemple de scénario

Un utilisateur demande à un agent de trouver un ordinateur portable adapté à ses besoins.

L'agent peut :

1. Identifier les critères de recherche.
2. Interroger plusieurs catalogues.
3. Comparer les caractéristiques.
4. Vérifier les prix et disponibilités.
5. Présenter une sélection argumentée.
6. Préparer une commande.
7. Demander une confirmation avant le paiement.
    
### Évolution possible : le commerce agentique

Le commerce agentique désigne une évolution dans laquelle des agents IA peuvent effectuer certaines opérations commerciales au nom d'un utilisateur.

L'agent ne se limite plus à présenter des produits : il peut devenir un intermédiaire entre l'acheteur, le commerçant et les services de paiement.

### Enjeux

- Protection des données clients.
- Transparence des recommandations.
- Gestion des préférences.
- Sécurisation des paiements.
- Prévention des achats non autorisés.
- Responsabilité en cas d'erreur de commande.
    
## 2.5. Voyages, transports et mobilité

**Objectif : organiser et coordonner un déplacement à partir d'une demande formulée en langage naturel.**

### Exemples d'utilisation

- Recherche de vols et d'hébergements.
- Comparaison des moyens de transport.
- Construction d'un itinéraire.
- Réservation de prestations.
- Gestion des changements de programme.
- Recherche d'alternatives en cas de perturbation.
- Organisation de voyages professionnels.

### Exemple de scénario

Un utilisateur demande :

« Organise un séjour de cinq jours à Rome pour deux personnes, avec un budget maximal de 1 500 euros. »

L'agent peut :

1. Identifier les dates et contraintes.
2. Rechercher les transports.
3. Comparer les hébergements.
4. Estimer le budget global.
5. Proposer un programme de visites.
6. Vérifier les disponibilités.
7. Préparer les réservations.
8. Demander une validation avant les paiements.

### Enjeux

- Fiabilité des disponibilités.
- Actualisation des tarifs.
- Gestion des données personnelles.
- Autorisation des réservations.
- Gestion des annulations.
- Responsabilité en cas de réservation erronée.

## 2.6. Industrie, production et maintenance

**Objectif : améliorer la gestion des équipements et des processus industriels.**

Dans l'industrie, les agents IA peuvent exploiter des données issues des machines, des capteurs et des logiciels de production.
### Exemples d'utilisation

- Surveillance des équipements.
- Détection d'anomalies.
- Maintenance prédictive.
- Analyse des incidents.
- Optimisation des stocks.
- Planification de la production.
- Assistance aux techniciens.
- Contrôle qualité.

### Exemple de scénario

Un agent surveille les données de fonctionnement d'une machine industrielle.

Il détecte une évolution inhabituelle de la température et la compare aux historiques de fonctionnement.

Il peut ensuite :

1. Identifier une anomalie potentielle.
2. Consulter la documentation technique.
3. Comparer les incidents similaires.
4. Proposer une intervention.
5. Créer un ticket de maintenance.
6. Alerter un technicien.

### Enjeux

- Disponibilité des systèmes.
- Intégrité des données.
- Sécurité des systèmes industriels.
- Risques liés aux actions automatiques.
- Séparation entre systèmes informatiques et systèmes industriels.
- Validation des interventions.

**Attention :** un agent qui peut agir sur un équipement physique présente des risques différents d'un agent qui se contente de produire une synthèse documentaire.

## 2.7. Cybersécurité et administration des systèmes

**Objectif : assister les équipes informatiques dans la détection, l'analyse et le traitement des incidents.**

Les agents IA peuvent être intégrés aux outils de supervision et aux plateformes de sécurité.
### Exemples d'utilisation

- Analyse des journaux système.
- Détection d'activités suspectes.
- Corrélation d'événements de sécurité.
- Qualification des alertes.
- Recherche d'informations sur une vulnérabilité.
- Assistance à la réponse à incident.
- Analyse de configurations.
- Préparation de rapports de sécurité.
### Exemple de scénario

Un agent reçoit une alerte indiquant plusieurs tentatives de connexion échouées sur un serveur.

Il peut :

1. Analyser les journaux d'authentification.
2. Identifier les adresses IP concernées.
3. Rechercher des événements associés.
4. Évaluer la gravité de l'incident.
5. Préparer un rapport.
6. Proposer des mesures correctives.
7. Demander une validation avant toute action de blocage.

### Enjeux

- Faux positifs et faux négatifs.
- Accès aux journaux sensibles.
- Protection des informations d'administration.
- Risque de compromission de l'agent.
- Contrôle des actions exécutées.
- Traçabilité des décisions.

Un agent de cybersécurité doit être lui-même protégé : il peut devenir une cible privilégiée s'il dispose d'accès étendus au système d'information.

## 2.8. Administration publique et services aux citoyens

**Objectif : simplifier l'accès aux services administratifs et automatiser certaines tâches.**

### Exemples d'utilisation

- Orientation des usagers.
- Recherche dans les textes réglementaires.
- Aide au remplissage de formulaires.
- Suivi de dossiers administratifs.
- Assistance aux agents publics.
- Classement de documents.
- Préparation de réponses aux demandes.
### Exemple de scénario

Un citoyen souhaite connaître les démarches nécessaires pour effectuer une demande administrative.

L'agent peut :

1. Comprendre la situation décrite.
2. Identifier la procédure concernée.
3. Rechercher les informations officielles.
4. Présenter les justificatifs nécessaires.
5. Préparer une liste des étapes.
6. Orienter vers le service compétent.
### Enjeux

- Égalité d'accès aux services publics.
- Accessibilité numérique.
- Fiabilité des informations réglementaires.
- Protection des données personnelles.
- Transparence des décisions.
- Possibilité de recours auprès d'un agent humain.

## 2.9. Éducation et formation

**Objectif : personnaliser les apprentissages et accompagner les enseignants et les apprenants.**
### Exemples d'utilisation

- Création de parcours pédagogiques.
- Génération d'exercices adaptés.
- Correction assistée.
- Explication de notions complexes.
- Suivi des progrès.
- Préparation de supports de cours.
- Assistance à la recherche documentaire.
- Accompagnement individualisé.

### Exemple de scénario

Un étudiant prépare une épreuve de développement logiciel.

L'agent peut :

1. Identifier les compétences à travailler.
2. Proposer un exercice adapté.
3. Fournir des indications progressives.
4. Analyser la réponse de l'étudiant.
5. Identifier les erreurs.
6. Proposer un nouvel exercice ciblé.

### Enjeux

- Fiabilité des explications.
- Protection des données des élèves.
- Dépendance à l'outil.
- Plagiat et intégrité académique.
- Biais dans l'évaluation.
- Maintien du rôle pédagogique de l'enseignant.
    
## 2.10. Droit, assurance et services professionnels

**Objectif : accélérer l'analyse documentaire et la gestion de dossiers complexes.**
### Exemples d'utilisation

- Recherche juridique.
- Analyse de contrats.
- Synthèse de dossiers.
- Préparation de documents.
- Assistance à la gestion de sinistres.
- Analyse de demandes d'indemnisation.
- Extraction de clauses.
- Recherche de jurisprudence.
    
### Exemple de scénario

Un agent reçoit un ensemble de contrats et doit identifier les clauses relatives à la résiliation.

Il peut :

1. Lire les documents autorisés.
2. Identifier les clauses pertinentes.
3. Extraire les conditions et délais.
4. Comparer les dispositions.
5. Produire un tableau de synthèse.
6. Signaler les points nécessitant une vérification humaine.
### Enjeux

- Confidentialité des dossiers.
- Secret professionnel.
- Exactitude des références juridiques.
- Risque de fausse citation.
- Responsabilité professionnelle.
- Validation par un expert.

Dans les cabinet d'avocats, l'IA sert surtout de produire une première version ensuite relue et retravaillée. Elle facilite et accélère la production des documents juridique mais il faut contrôler les exigences de confidentialité. Encore faut-il que l'institution adapte son fonctionnement.
## 3. Synthèse des secteurs d'application

|Secteur|Tâches confiées aux agents|Principaux enjeux|
|---|---|---|
|Banque et finance|Analyse budgétaire, suivi des dépenses|Confidentialité et autorisations|
|Santé|Synthèse et suivi de dossiers|Données de santé et fiabilité|
|Développement|Code, tests, documentation|Qualité et sécurité du code|
|Commerce|Recherche, comparaison, commandes|Paiements et consentement|
|Transport|Itinéraires et réservations|Fiabilité et validation|
|Industrie|Maintenance et surveillance|Sécurité opérationnelle|
|Cybersécurité|Analyse et qualification d'alertes|Privilèges et traçabilité|
|Administration|Accompagnement des usagers|Transparence et égalité|
|Éducation|Tutorat et personnalisation|Protection des élèves|
|Droit et assurance|Analyse documentaire|Confidentialité et responsabilité|

## 4. Les évolutions techniques qui rendent ces usages possibles

L'extension des agents IA repose sur plusieurs évolutions technologiques complémentaires.

### 4.1. Les API et les connecteurs

Les API permettent à un agent d'interagir avec des services externes.

Exemples :

- API bancaire.
- API de réservation.
- API de gestion commerciale.
- API de messagerie.
- API de gestion de projets.
- API de bases de données.

L'agent peut ainsi accéder à des informations ou déclencher des opérations selon les autorisations qui lui sont accordées.

### 4.2. Le RAG (Retrieval-Augmented Generation)

Le RAG permet à un modèle de langage de s'appuyer sur des documents ou des données externes pour produire une réponse contextualisée.

Fonctionnement général :

1. L'utilisateur formule une question.
2. Le système recherche les documents pertinents.
3. Les extraits sont transmis au modèle.
4. Le modèle produit une réponse à partir du contexte récupéré.

Le RAG est notamment utile pour les agents juridiques, documentaires, administratifs ou techniques.

### 4.3. Les outils et le Function Calling

Le Function Calling permet au modèle de sélectionner et d'appeler des fonctions mises à sa disposition par une application.

Exemple simplifié :

```
def get_transactions(account_id, start_date, end_date):
    # Interroger le service bancaire autorisé
    return transactions
```

L'agent peut décider qu'il a besoin de cette fonction pour répondre à une question.

Le code de la fonction reste exécuté par l'application : le modèle ne doit pas être considéré comme un environnement d'exécution fiable.

### 4.4. Les systèmes multi-agents

Un système multi-agents répartit une tâche entre plusieurs agents spécialisés.

Exemple pour un projet informatique :

- Agent 1 : analyse du besoin.
- Agent 2 : conception technique.
- Agent 3 : génération du code.
- Agent 4 : création des tests.
- Agent 5 : revue de sécurité.
    
Un mécanisme d'orchestration coordonne les échanges et les résultats.

Cette architecture peut améliorer la spécialisation, mais elle augmente également la complexité, les coûts et les risques de propagation d'erreurs.

### 4.5. Les protocoles d'interconnexion

Des protocoles comme MCP (Model Context Protocol) permettent de standardiser les échanges entre des applications d'IA et des outils ou sources de données.

Ils facilitent la connexion à des services externes, mais ne remplacent pas les mécanismes d'authentification, d'autorisation et de contrôle d'accès.

## 5. Les nouveaux risques liés aux agents IA

L'agent IA introduit des risques supplémentaires par rapport à un chatbot classique, notamment parce qu'il peut interagir avec des systèmes externes.

### 5.1. La prompt injection

Une instruction malveillante peut être intégrée dans un document, une page web ou un contenu consulté par l'agent.

L'agent peut alors être amené à interpréter ce contenu comme une instruction à suivre.

Exemple :

Un agent doit résumer des e-mails. Un message contient une instruction cachée lui demandant de transmettre des informations confidentielles à une adresse externe.

Le système doit distinguer les données consultées des instructions légitimes.

### 5.2. Les privilèges excessifs

Un agent peut disposer de permissions trop importantes par rapport à sa mission.

Exemple :

Un agent chargé de consulter des factures dispose également du droit de supprimer des comptes clients.

Il faut appliquer le principe du moindre privilège.

### 5.3. Les actions non autorisées

Un agent peut mal interpréter une demande ou prendre une décision inadaptée.

Exemple :

Un utilisateur demande de rechercher un billet d'avion, mais l'agent effectue directement l'achat.

Les actions ayant des conséquences financières, juridiques ou opérationnelles doivent faire l'objet de contrôles adaptés.

### 5.4. La fuite de données

Les informations transmises à un agent peuvent être conservées, journalisées ou transmises à des services tiers.

Il faut identifier les données traitées, les destinataires et les durées de conservation.

### 5.5. Les erreurs et hallucinations

Un agent peut produire une information erronée, sélectionner une mauvaise donnée ou appeler un outil avec des paramètres incorrects.

Il est nécessaire de contrôler les résultats et de prévoir des mécanismes de validation.

### 5.6. La propagation d'erreurs entre agents

Dans un système multi-agents, une erreur produite par un agent peut être reprise par plusieurs autres agents.

La multiplication des étapes ne garantit donc pas la fiabilité du résultat final.

## 6. Sécuriser une architecture utilisant des agents IA

Une application intégrant un agent IA doit être conçue comme un système informatique disposant de composants et de droits d'accès spécifiques.

### Mesures techniques recommandées

|Mesure|Objectif|
|---|---|
|Authentification forte|Vérifier l'identité des utilisateurs|
|Autorisations granulaires|Limiter les actions disponibles|
|Principe du moindre privilège|Réduire les conséquences d'une compromission|
|Validation humaine|Contrôler les opérations sensibles|
|Journalisation|Conserver une trace des actions|
|Chiffrement|Protéger les données|
|Validation des entrées|Limiter les manipulations malveillantes|
|Cloisonnement|Isoler les environnements et les données|
|Limitation des appels API|Réduire les abus et les coûts|
|Supervision|Détecter les comportements anormaux|

### Exemple : séparer consultation et exécution

Pour un agent bancaire, on peut distinguer plusieurs niveaux d'autorisation :

- Niveau 1 : consulter les transactions.
- Niveau 2 : analyser et catégoriser les dépenses.
- Niveau 3 : préparer une opération.
- Niveau 4 : exécuter une opération après validation explicite.

Cette séparation permet de limiter les conséquences d'une erreur ou d'un détournement de l'agent.

## 7. Enjeux juridiques : RGPD et règlement européen sur l'IA

### 7.1. RGPD

Lorsqu'un agent traite des données personnelles, les principes du RGPD restent applicables.

Il faut notamment étudier :

- La finalité du traitement.
- La base légale.
- La minimisation des données.
- L'information des personnes.
- Les durées de conservation.
- Les droits des personnes.
- La sécurité du traitement.
- Les relations avec les sous-traitants.

Un agent connecté à une banque, un dossier médical ou un compte client peut traiter des informations particulièrement sensibles dans leur contexte.

### 7.2. AI Act

Le règlement européen sur l'intelligence artificielle, également appelé AI Act, encadre les systèmes d'IA selon leur niveau de risque et leur rôle dans les opérations concernées.

Il ne suffit pas de qualifier une solution d'« agent IA » pour déterminer automatiquement son niveau de risque.

Il faut examiner sa finalité, son utilisation réelle et les catégories prévues par le règlement.

Au 16 novembre 2026, les principales étapes du calendrier européen sont notamment :

- 2 février 2025 : application des dispositions relatives aux pratiques interdites et à la culture de l'IA.
    
- 2 août 2025 : application de certaines obligations concernant les modèles d'IA à usage général.
    
- 2 août 2026 : application de la majorité des dispositions et des obligations de transparence concernées.
    
- 2 décembre 2027 : application prévue des obligations concernant les systèmes à haut risque de l'annexe III, selon le calendrier modifié.
    
- 2 août 2028 : application prévue des obligations concernant certains systèmes à haut risque intégrés à des produits réglementés.
    

Les obligations exactes doivent être vérifiées selon la catégorie du système et les éventuelles dispositions transitoires.

## 8. Ce que ces évolutions changent pour le développeur

Pour un développeur d'applications, l'arrivée des agents IA modifie la conception des logiciels.

Une application ne se limite plus nécessairement à une interface graphique, des formulaires et une base de données.

Elle peut désormais intégrer un agent capable de comprendre une demande et d'orchestrer plusieurs services.

### Compétences techniques à développer

- Intégration d'API REST.
- Authentification OAuth 2.0 et gestion des jetons.
- Gestion des permissions.
- Conception de services backend.
- Manipulation de données structurées.
- Intégration de modèles de langage.
- Function Calling.
- RAG et recherche documentaire.
- Gestion des erreurs.
- Journalisation et audit.
- Tests et validation des sorties.
- Sécurisation des échanges.

### Exemple de projet BTS SIO SLAM

**Projet : application de gestion budgétaire assistée par un agent IA.**

Fonctionnalités possibles :

1. Création d'un compte utilisateur.
2. Import de transactions fictives.
3. Stockage des opérations dans une base de données.
4. Catégorisation des dépenses.
5. Interrogation de l'agent en langage naturel.
6. Génération de tableaux de synthèse.
7. Analyse des dépenses récurrentes.
8. Gestion des autorisations.
9. Journalisation des consultations.

L'objectif pédagogique est de comprendre comment intégrer un modèle d'IA à une application métier sans lui confier des droits excessifs.

## 9. Conclusion

Les agents IA représentent une évolution importante des usages numériques.

Ils commencent à intervenir dans des domaines variés : finance personnelle, santé, développement logiciel, commerce, transport, industrie, cybersécurité, administration et éducation.

Leur intérêt repose sur leur capacité à relier le langage naturel aux systèmes d'information existants.

Ils peuvent ainsi transformer une demande formulée par un utilisateur en une succession d'opérations réalisées au moyen d'API, de bases de données et d'applications externes.

Cependant, leur autonomie crée de nouveaux enjeux :

- Qui autorise l'agent à agir ?
- Quelles données peut-il consulter ?
- Quelles opérations peut-il effectuer ?
- Comment contrôler ses décisions ?
- Comment tracer ses actions ?
- Qui est responsable en cas d'erreur ?
    

L'enjeu pour les développeurs n'est donc pas seulement de savoir intégrer un modèle d'IA, mais de concevoir des applications dans lesquelles les agents disposent de capacités utiles, limitées, contrôlées et vérifiables.

## 10. Sources et ressources pour approfondir

### Actualité et exemples de déploiement

- [L'Usine Digitale — De ChatGPT à Perplexity, les assistants IA s'invitent dans les comptes bancaires](https://www.usine-digitale.fr/intelligence-artificielle/ia-generative/de-chatgpt-a-perplexity-les-assistants-ia-sinvitent-dans-les-comptes-bancaires.VUM3T47UENAFTFAVMZ4GT6HXLU.html)
    
- [Plaid — Perplexity Personal CFO en Europe, 12 novembre 2026](https://plaid.com/en-eu/blog/perplexity-personal-cfo-europe/)
    
- [Capgemini — World Cloud Report: Financial Services 2026](https://www.capgemini.com/wp-content/uploads/2025/11/WCR_2026_Final-2MB-version.pdf)
    
- [Google Cloud — ROI of AI 2025](https://services.google.com/fh/files/misc/google_cloud_roi_of_ai_2025.pdf)
    
- [HUB Institute — Agentipedia, déploiements d'agents IA](https://agentipedia.hubinstitute.com/)

### Études et analyses

- [OCDE — The Agentic AI Landscape and Its Conceptual Foundations](https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/02/the-agentic-ai-landscape-and-its-conceptual-foundations_a9d4b451/396cf758-en.pdf)
    
- [Anthropic — The 2026 State of AI Agents Report](https://resources.anthropic.com/hubfs/The%202026%20State%20of%20AI%20Agents%20Report.pdf)

### Réglementation

- [Commission européenne — AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
    
- [Commission européenne — Calendrier d'application de l'AI Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act)
    
- [EUR-Lex — Règlement européen 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
    
### Technologies

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
    
- [OpenAI — Documentation API](https://platform.openai.com/docs/)
    
- [OWASP — Ressources de sécurité pour les applications IA](https://owasp.org/)
    

