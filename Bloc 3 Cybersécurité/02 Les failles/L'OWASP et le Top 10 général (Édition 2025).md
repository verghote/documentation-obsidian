
L'**OWASP Top 10:2025** est le référentiel général de la fondation OWASP recensant les dix catégories de risques de sécurité les plus critiques pour les applications web. Chaque risque est détaillé ci-dessous avec son mécanisme, un exemple concret d'exploitation et les mesures de prévention associées.

## A01:2025 — Contrôle d'accès défaillant (_Broken Access Control_)

### Mécanisme

Le contrôle d'accès garantit que les utilisateurs ne peuvent pas agir en dehors de leurs permissions prévues. Lorsqu'il est défaillant, un utilisateur peut consulter, modifier ou supprimer des données qui ne lui appartiennent pas, ou exécuter des actions réservées à un rôle supérieur (comme un administrateur). Cette catégorie intègre également la falsification de requête côté serveur (SSRF?).

### Exemple d'attaque

Un utilisateur connecté modifie un paramètre dans l'URL de son espace client (`[https://exemple.fr/compte?id=1042](https://exemple.fr/compte?id=1042)` remplacé par `id=1043`) et accède directement au profil et aux factures d'un autre client, car l'application ne vérifie pas que l'identifiant demandé correspond à la session active.

### Prévention et remédiation

- **Refus par défaut (_Deny by default_) :** Bloquer tout accès par défaut, sauf pour les ressources explicitement publiques.
    
- **Vérification systématique côté serveur :** Contrôler les permissions et la propriété des données à chaque requête, jamais uniquement côté navigateur.
    
- **Journalisation et alerte :** Enregistrer les tentatives d'accès refusées et alerter les administrateurs en cas de répétition anormale.
    

## A02:2025 — Mauvaise configuration de la sécurité (_Security Misconfiguration_)

### Mécanisme

Ce risque survient lorsque l'application, le serveur web, la base de données ou l'infrastructure cloud est déployé avec des paramètres par défaut non sécurisés, des fonctionnalités inutiles activées, des permissions trop larges ou des messages d'erreur révélant l'architecture interne.

### Exemple d'attaque

Un serveur de production laisse activé le mode débogage ou expose un répertoire d'administration par défaut (`/admin` ou `/phpmyadmin`) avec des identifiants d'usine, ou renvoie une trace d'erreur (_stack trace_) complète dévoilant la version du framework et la structure des tables SQL.

### Prévention et remédiation

- **Durcissement (_Hardening_) automatisé :** Déployer des configurations minimales et reproductibles, sans fonctionnalités, ports ni comptes d'exemple inutiles.
    
- **Séparation des environnements :** Isoler strictement les environnements de développement, de test et de production.
    
- **Gestion sécurisée des erreurs :** Masquer les détails techniques dans les messages d'erreur affichés aux utilisateurs en production.
    

## A03:2025 — Défaillances de la chaîne d'approvisionnement logicielle (_Software Supply Chain Failures_)

### Mécanisme

Les applications modernes assemblent de nombreuses bibliothèques tierces, frameworks, images de conteneurs et outils de compilation (CI/CD?). Une vulnérabilité connue dans une dépendance ou la compromission d'un dépôt de paquets expose directement l'application finale.

### Exemple d'attaque

Une application utilise une version obsolète d'une bibliothèque de traitement d'images ou de sérialisation contenant une faille publique d'exécution de code à distance (RCE?), ou télécharge un paquet malveillant portant un nom quasi identique à une bibliothèque légitime (_typosquatting_).

### Prévention et remédiation

- **Inventaire des composants (SBOM?) :** Maintenir la liste à jour de toutes les dépendances directes et indirectes.
    
- **Analyse continue des vulnérabilités :** Intégrer des outils automatisés de contrôle des dépendances dans la chaîne de compilation et appliquer rapidement les correctifs de sécurité.
    
- **Sources officielles et signatures :** Télécharger uniquement les paquets depuis des dépôts vérifiés et contrôler leur intégrité cryptographique.
    

## A04:2025 — Défaillances cryptographiques (_Cryptographic Failures_)

### Mécanisme

Anciennement appelée _Exposition de données sensibles_, cette catégorie concerne l'absence de chiffrement ou l'utilisation d'algorithmes cryptographiques faibles, obsolètes ou mal implémentés pour protéger les données au repos (bases de données, sauvegardes) et en transit (communications réseau).

### Exemple d'attaque

Une application stocke les mots de passe des utilisateurs avec un algorithme de hachage rapide et obsolète (MD5 ou SHA-1) sans sel (_salt_), ou transmet des données d'authentification en HTTP clair, permettant l'interception sur le réseau ou le cassage rapide des mots de passe en cas de fuite.

### Prévention et remédiation

- **Chiffrement en transit :** Imposer HTTPS (TLS 1.2 minimum, idéalement TLS 1.3) sur l'ensemble des échanges et activer l'en-tête HSTS?.
    
- **Hachage robuste des mots de passe :** Utiliser des fonctions dédiées et lentes comme **Argon2id**, **bcrypt** ou **scrypt**.
    
- **Gestion rigoureuse des clés :** Ne jamais stocker de clés de chiffrement ou de secrets dans le code source ; utiliser un gestionnaire de secrets dédié et renouveler régulièrement les clés.
    

## A05:2025 — Injection (_Injection_)

### Mécanisme

Une faille d'injection se produit lorsque des données fournies par l'utilisateur (formulaires, paramètres d'URL, en-têtes HTTP) sont transmises directement à un interpréteur (moteur SQL, NoSQL, shell système, moteur de template ou navigateur web) sans séparation entre les données et les commandes, permettant à l'attaquant de modifier l'instruction exécutée.

### Exemple d'attaque

- **Injection SQL :** Dans un formulaire de connexion, un attaquant saisit `' OR '1'='1` dans le champ identifiant ; si la requête est construite par concaténation de chaînes, la base de données valide l'authentification sans connaître le mot de passe.
    
- **Cross-Site Scripting (XSS?) :** Un commentaire contenant une balise `<script>` est enregistré puis affiché tel quel aux autres visiteurs, permettant le vol de leurs jetons de session.
    

### Prévention et remédiation

- **Requêtes paramétrées (_Prepared Statements_) :** Toujours utiliser des requêtes préparées ou un ORM? sécurisé pour isoler les données des commandes SQL.
    
- **Validation et échappement contextuel :** Valider le format des entrées côté serveur (listes blanches) et encoder systématiquement les données affichées dans les pages HTML.
    
- **Politique de sécurité du contenu (CSP?) :** Restreindre l'exécution de scripts non autorisés dans le navigateur.
    

## A06:2025 — Conception non sécurisée (_Insecure Design_)

### Mécanisme

Contrairement aux bugs d'implémentation (un code mal écrit), la conception non sécurisée désigne des failles présentes **dès l'architecture ou la définition des règles métiers**. Même une implémentation techniquement parfaite ne peut pas corriger un processus métier pensé sans contraintes de sécurité.

### Exemple d'attaque

Une fonctionnalité de récupération de mot de passe repose uniquement sur des questions secrètes faciles à deviner (« Quel est le nom de votre premier animal ? ») sans limite de tentatives ni vérification secondaire, permettant la prise de contrôle de n'importe quel compte.

### Prévention et remédiation

- **Modélisation des menaces (_Threat Modeling_) :** Analyser les scénarios d'abus dès la phase de conception de chaque nouvelle fonctionnalité.
    
- **Patrons de conception sécurisés :** Intégrer des mécanismes de sécurité natifs (limitation de tentatives, validation multi-étapes, séparation des privilèges) dans les spécifications fonctionnelles.
    

## A07:2025 — Défaillances d'authentification (_Authentication Failures_)

### Mécanisme

Cette catégorie regroupe les failles liées à la vérification de l'identité des utilisateurs et à la gestion de leurs sessions : acceptation de mots de passe faibles, absence de protection contre la force brute, exposition d'identifiants de session dans l'URL ou mauvaise invalidation de session lors de la déconnexion.

### Exemple d'attaque

Un site web génère des identifiants de session prévisibles ou ne régénère pas l'identifiant de session après la connexion (_session fixation_), permettant à un attaquant d'usurper la session d'une victime après lui avoir fait suivre un lien piégé.

### Prévention et remédiation

- **Authentification multifacteur (MFA) :** Déployer la MFA, en particulier pour les comptes à privilèges et les opérations sensibles.
    
- **Politique de mots de passe robuste :** Exiger des mots de passe longs et vérifier qu'ils ne figurent pas dans les listes de mots de passe compromis connus.
    
- **Gestion sécurisée des sessions :** Générer des identifiants de session aléatoires côté serveur, les transmettre via des cookies sécurisés (`HttpOnly`, `Secure`, `SameSite`) et les invalider immédiatement à la déconnexion.
    

## A08:2025 — Défaillances de l'intégrité des logiciels et des données (_Software or Data Integrity Failures_)

### Mécanisme

Ce risque apparaît lorsqu'une application fait confiance à du code, des mises à jour, des plugins ou des données sérialisées provenant de sources externes ou modifiables par l'utilisateur, sans vérifier leur authenticité ni leur intégrité.

### Exemple d'attaque

Une application stocke l'état de l'utilisateur dans un objet sérialisé côté client (cookie ou champ caché) et le désérialise directement côté serveur sans signature ; un attaquant modifie l'objet sérialisé pour altérer son rôle ou déclencher l'exécution de code lors de la désérialisation.

### Prévention et remédiation

- **Vérification des signatures numériques :** Contrôler la signature cryptographique de toute mise à jour, bibliothèque ou donnée critique avant exécution ou traitement.
    
- **Éviter la désérialisation non sécurisée :** Privilégier des formats de données simples (comme JSON) avec validation stricte de schéma plutôt que la sérialisation d'objets natifs.
    

## A09:2025 — Défaillances de journalisation et d'alerte (_Security Logging and Alerting Failures_)

### Mécanisme

Sans enregistrement fiable des événements de sécurité et sans système d'alerte actif, une organisation ne peut ni détecter une intrusion en cours, ni en comprendre l'origine après coup. Les attaquants exploitent ce manque de visibilité pour persister sur le système pendant des semaines.

### Exemple d'attaque

Un attaquant effectue des milliers d'essais de connexion et extrait progressivement une base de données clients sans qu'aucune alerte ne soit déclenchée ni qu'aucun journal exploitable ne permette d'identifier les comptes compromis.

### Prévention et remédiation

- **Journaliser les événements critiques :** Enregistrer les connexions (réussies et échouées), les échecs de contrôle d'accès, les modifications de privilèges et les erreurs de validation importantes avec horodatage et contexte.
    
- **Protection et centralisation des journaux :** Transmettre les logs en temps réel vers un système centralisé (SIEM?) protégé contre l'altération, sans jamais y inscrire de secrets (mots de passe, jetons).
    
- **Alertes automatisées :** Définir des seuils d'alerte déclenchant une investigation rapide en cas de comportement suspect.
    

## A10:2025 — Mauvaise gestion des conditions exceptionnelles (_Mishandling of Exceptional Conditions_)

### Mécanisme

Nouvelle entrée marquante de l'édition 2025, cette catégorie couvre les situations où l'application réagit de manière non sécurisée face à une erreur imprévue, une panne d'un service tiers, un dépassement de capacité ou un état incohérent (notamment le principe dit _fail-open_, où un échec de vérification accorde l'accès au lieu de le refuser).

### Exemple d'attaque

Lorsqu'un microservice d'autorisation ne répond pas dans le délai imparti (_timeout_), l'application principale intercepte l'exception réseau et laisse passer la requête par défaut au lieu de la bloquer, permettant à un utilisateur non autorisé d'accéder à une ressource protégée.

### Prévention et remédiation

- **Échec sécurisé (_Fail closed / Fail safe_) :** Garantir que toute exception, erreur technique ou expiration de délai entraîne systématiquement le refus de l'opération en cours.
    
- **Gestion centralisée et cohérente des exceptions :** Capturer toutes les erreurs à chaque couche de l'application, restaurer un état propre (annulation des transactions en cours) et tester explicitement les cas limites et pannes de dépendances.
    

## Synthèse globale — OWASP Top 10:2025

|Code|Nom du risque|Cible principale|Mesure de défense clé|
|---|---|---|---|
|**A01:2025**|Contrôle d'accès défaillant|Permissions et ressources (inclut SSRF)|Refus par défaut et vérification serveur|
|**A02:2025**|Mauvaise configuration de la sécurité|Serveurs, cloud, frameworks|Durcissement (_hardening_) et erreurs génériques|
|**A03:2025**|Chaîne d'approvisionnement logicielle|Dépendances tierces et CI/CD|Inventaire (SBOM) et analyse des failles|
|**A04:2025**|Défaillances cryptographiques|Données sensibles en transit/repos|TLS récent, Argon2id/bcrypt, gestion des clés|
|**A05:2025**|Injection|Bases de données, OS, navigateurs (XSS)|Requêtes préparées et échappement contextuel|
|**A06:2025**|Conception non sécurisée|Architecture et logique métier|Modélisation des menaces dès la conception|
|**A07:2025**|Défaillances d'authentification|Comptes et gestion de sessions|MFA, mots de passe robustes, cookies sécurisés|
|**A08:2025**|Intégrité des logiciels et données|Mises à jour et objets sérialisés|Signatures numériques et validation stricte|
|**A09:2025**|Journalisation et alerte|Détection et réponse aux incidents|Logs centralisés protégés et alertes actives|
|**A10:2025**|Conditions exceptionnelles|Gestion des erreurs et états limites|Comportement _fail-closed_ sur toute exception|