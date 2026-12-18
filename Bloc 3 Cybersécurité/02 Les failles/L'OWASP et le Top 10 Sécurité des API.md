
## 1. Qu'est-ce que l'OWASP ?

L'**OWASP** (_Open Worldwide Application Security Project_, anciennement _Open Web Application Security Project_) est une **fondation internationale à but non lucratif** créée en 2001, dédiée à l'amélioration de la sécurité des logiciels.

### Missions et fonctionnement

- **Indépendance et ouverture :** L'OWASP est neutre vis-à-vis des éditeurs commerciaux. Toutes ses publications, méthodologies, outils et documentations sont libres d'accès et gratuits (_open source_).
    
- **Communauté mondiale :** Le projet repose sur des centaines de chapitres locaux à travers le monde et des milliers de contributeurs (chercheurs en sécurité, développeurs, architectes, RSSI).
    
- **Référentiels de référence :** L'OWASP publie des standards devenus incontournables dans l'industrie et la conformité réglementaire (PCI-DSS, ISO 27001, audits de sécurité) :
    
    - **OWASP Top 10 (Web) :** Les 10 risques les plus critiques pour les applications web classiques.
        
    - **OWASP API Security Top 10 :** Le classement dédié spécifiquement aux architectures orientées API (REST, GraphQL, SOAP, gRPC).
        
    - **OWASP ASVS** (_Application Security Verification Standard_) : Un cadre d'exigences techniques pour tester et concevoir des applications sécurisées.
        
    - **Outils open source :** OWASP ZAP (proxy d'analyse de sécurité), OWASP Dependency-Check (analyse des vulnérabilités des dépendances), etc.
        

## 2. Pourquoi un classement spécifique aux API ?

Les applications modernes reposent sur des architectures découplées (applications mobiles, _Single Page Applications_, microservices, intégrations B2B) qui communiquent via des **API**. Contrairement aux applications web traditionnelles qui renvoient des pages HTML complètes :

- Les API exposent directement la **logique métier** et la **structure des données** (JSON, XML) ;
- Elles multiplient les points d'entrée (_endpoints_) et manipulent massivement des identifiants d'objets ;
- Les contrôles d'accès y sont plus complexes à maintenir de façon homogène.

Le référentiel **OWASP API Security Top 10 (édition 2023)** recense les dix vulnérabilités les plus fréquentes et les plus critiques sur ces interfaces.

## 3. Les 10 risques de l'OWASP API Security Top 10 (2023)

### API01:2023 — Autorisation au niveau des objets rompue (_Broken Object Level Authorization — BOLA_)

- **Mécanisme :** L'API reçoit un identifiant d'objet (ID, UUID, référence) fourni par le client et accède directement à la ressource en base de données sans vérifier si l'utilisateur authentifié possède les droits sur cet objet précis. Historiquement connue sous le nom d'_IDOR_ (_Insecure Direct Object Reference_).
    
- **Exemple d'attaque :** Un client connecté consulte sa commande via `GET /api/v1/commandes/1052`. Il modifie l'identifiant en `1051` et accède aux données personnelles et bancaires d'un autre client.
    
- **Remédiation :**
    
    - Vérifier systématiquement côté serveur l'appartenance ou le droit d'accès (`ownership`) sur chaque objet manipulé.
        
    - Centraliser les contrôles d'autorisation plutôt que de les réécrire dans chaque contrôleur.
        
    - Utiliser des identifiants non prévisibles (UUID) en complément des vérifications d'autorisation, jamais en remplacement.
        

### API02:2023 — Authentification rompue (_Broken Authentication_)

- **Mécanisme :** Les mécanismes permettant d'identifier l'appelant sont mal implémentés ou mal configurés, permettant à un attaquant de contourner l'authentification ou d'usurper l'identité d'un utilisateur légitime (vol ou falsification de jetons JWT/OAuth, force brute).
    
- **Exemple d'attaque :** Un endpoint `POST /api/v1/auth/login` n'impose aucune limite de tentatives, permettant une attaque par _credential stuffing_ automatisée, ou l'API accepte des jetons JWT expirés ou signés avec un algorithme faible.
    
- **Remédiation :**
    
    - Valider rigoureusement chaque jeton (signature, algorithme autorisé, émetteur `iss`, audience `aud`, expiration `exp`).
        
    - Appliquer une limitation de débit (_rate limiting_), un verrouillage temporaire et l'authentification multifacteur (MFA) sur les routes sensibles.
        
    - Donner une durée de vie courte aux jetons d'accès et prévoir un mécanisme de révocation propre.
        

### API03:2023 — Autorisation rompue au niveau des propriétés d'objets (_Broken Object Property Level Authorization — BOPLA_)

- **Mécanisme :** L'utilisateur a le droit d'accéder à l'objet, mais l'API ne restreint pas l'accès aux **champs spécifiques** de cet objet. Ce risque regroupe l'_exposition excessive de données_ en lecture et l'_affectation de masse_ (_Mass Assignment_) en écriture.
    
- **Exemple d'attaque :** Lors d'une mise à jour de profil (`PATCH /api/v1/profil`), un utilisateur ajoute `"role": "ADMIN"` ou `"estValide": true` dans le JSON envoyé ; l'API met à jour directement l'entité en base et élève ses privilèges.
    
- **Remédiation :**
    
    - Ne jamais exposer ni lier directement les entités de base de données aux requêtes HTTP ; utiliser des objets dédiés (**DTO** — _Data Transfer Objects_).
        
    - Définir une liste blanche explicite des propriétés autorisées en entrée (écriture) et en sortie (lecture) selon le rôle de l'utilisateur.
        
    - Valider strictement la structure des requêtes avec un schéma JSON / OpenAPI rejetant les champs non prévus.
        

### API04:2023 — Consommation illimitée des ressources (_Unrestricted Resource Consumption_)

- **Mécanisme :** L'API n'encadre pas la quantité de ressources (CPU, mémoire, bande passante, stockage, appels payants à des services tiers) qu'un client peut solliciter, exposant le système à un déni de service (DoS) ou à des pertes financières.
    
- **Exemple d'attaque :** Un attaquant appelle `GET /api/v1/articles?taillePage=5000000` ou déclenche en boucle une route d'envoi de code de vérification par SMS, saturant le serveur ou générant une facture fournisseur exorbitante.
    
- **Remédiation :**
    
    - Mettre en place un _rate limiting_ par utilisateur, clé API et adresse IP.
        
    - Imposer des plafonds stricts sur la taille des requêtes, des fichiers envoyés et de la pagination.
        
    - Configurer des délais d'expiration (_timeouts_) et des quotas métiers sur les opérations coûteuses.
        

### API05:2023 — Violation des autorisations au niveau des fonctions (_Broken Function Level Authorization — BFLA_)

- **Mécanisme :** Séparation insuffisante entre les fonctions standards et les fonctions d'administration ou privilégiées. L'accès aux routes sensibles n'est souvent masqué que dans l'interface graphique, sans vérification des rôles côté serveur lors de l'appel HTTP.
    
- **Exemple d'attaque :** Un utilisateur standard découvre l'endpoint `DELETE /api/v1/admin/utilisateurs/48` en analysant le code JavaScript de l'application front-end et l'appelle directement avec son jeton standard pour supprimer un compte.
    
- **Remédiation :**
    
    - Appliquer le principe du **refus par défaut** (_deny by default_) et du moindre privilège sur toutes les routes.
        
    - Vérifier systématiquement le rôle et les permissions côté serveur pour chaque endpoint et chaque méthode HTTP (`GET`, `POST`, `PUT`, `DELETE`).
        
    - Auditer régulièrement la matrice des permissions sur l'ensemble des routes d'administration.
        

### API06:2023 — Accès sans restriction aux flux métiers sensibles (_Unrestricted Access to Sensitive Business Flows_)

- **Mécanisme :** Exploitation automatisée d'une fonctionnalité métier tout à fait légitime, à une fréquence ou une échelle qui nuit au fonctionnement économique du service (absence de protection contre les bots).
    
- **Exemple d'attaque :** Des robots automatisés réservent instantanément tout le stock d'un produit en édition limitée ou de billets de spectacle via `POST /api/v1/reservations` dès l'ouverture des ventes (_scalping_).
    
- **Remédiation :**
    
    - Identifier les parcours métiers critiques sensibles à l'automatisation (achats limités, parrainages, avis, votes).
        
    - Déployer des mécanismes anti-bot (analyse comportementale, empreinte navigateur, CAPTCHA) et des règles métiers (limite par compte vérifié ou moyen de paiement).
        

### API07:2023 — Falsification de requête côté serveur (_Server-Side Request Forgery — SSRF_)

- **Mécanisme :** L'API récupère une ressource distante à partir d'une URL ou URI fournie par l'utilisateur sans validation suffisante. L'attaquant détourne le serveur de l'API pour lui faire interroger des services internes protégés derrière le pare-feu.
    
- **Exemple d'attaque :** Une fonctionnalité d'import d'avatar accepte l'URL `[http://169.254.169.254/latest/meta-data/](http://169.254.169.254/latest/meta-data/)` ou `http://localhost:8080/admin` ; le serveur exécute la requête en local et renvoie des secrets d'infrastructure à l'attaquant.
    
- **Remédiation :**
    
    - Valider les URL via une liste blanche (_allowlist_) stricte de domaines et de protocoles autorisés.
        
    - Résoudre l'adresse IP cible avant connexion et bloquer toutes les plages d'adresses privées, locales ou réservées (`127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`, `169.254.169.254`).
        
    - Désactiver le suivi automatique des redirections HTTP et cloisonner les flux réseau sortants (_egress_).
        

### API08:2023 — Mauvaise configuration de la sécurité (_Security Misconfiguration_)

- **Mécanisme :** Déploiement d'API ou d'infrastructures (serveurs web, conteneurs, passerelles API, cloud) avec des paramètres par défaut non sécurisés, des politiques CORS trop permissives ou des messages d'erreur techniques exposés.
    
- **Exemple d'attaque :** L'API retourne des traces d'erreur complètes (_stack traces_) révélant la structure de la base de données, ou autorise n'importe quelle origine CORS (`Access-Control-Allow-Origin: *`) avec transmission de cookies de session.
    
- **Remédiation :**
    
    - Automatiser le durcissement (_hardening_) des environnements et désactiver les fonctionnalités, ports et méthodes HTTP inutiles.
        
    - Restreindre la politique CORS aux domaines autorisés et appliquer les en-têtes de sécurité HTTP (`HSTS`, `X-Content-Type-Options`, `Cache-Control`).
        
    - Renvoyer des messages d'erreur génériques en production et consigner les détails techniques uniquement dans les journaux internes.
        

### API09:2023 — Gestion incorrecte des ressources (_Improper Inventory Management_)

- **Mécanisme :** Multiplication non maîtrisée des versions d'API (`v1`, `v2`, `beta`), des environnements (`dev`, `test`, `prod`) et des endpoints de diagnostic, entraînant le maintien en ligne d'anciennes versions vulnérables ou non documentées (_API fantômes_).
    
- **Exemple d'attaque :** Une faille d'authentification est corrigée sur `/api/v2/paiements`, mais l'ancienne version `/api/v1/paiements` reste accessible en production sans correctif et est exploitée par un attaquant.
    
- **Remédiation :**
    
    - Maintenir un inventaire exhaustif et à jour de tous les hôtes, versions, environnements et endpoints exposés.
        
    - Définir un cycle de vie clair avec décommissionnement effectif des anciennes versions d'API.
        
    - Isoler les environnements de préproduction/test et désactiver les routes de débogage en production.
        

### API10:2023 — Consommation non sécurisée des API tierces (_Unsafe Consumption of APIs_)

- **Mécanisme :** Confiance aveugle accordée aux données reçues d'API externes ou partenaires. Si le service tiers est compromis ou altéré, les données malveillantes renvoyées peuvent compromettre l'application qui les consomme.
    
- **Exemple d'attaque :** Une API interne récupère des données depuis un fournisseur externe et les insère directement dans une requête SQL ou une page web sans validation ni échappement, déclenchant une injection SQL ou une faille XSS.
    
- **Remédiation :**
    
    - Considérer toute donnée provenant d'une API tierce comme non fiable : valider son format, son type et l'assainir avant traitement ou stockage.
        
    - Chiffrer systématiquement les communications sortantes (TLS), vérifier les certificats et imposer des timeouts et limites de taille sur les réponses externes.
        

## 4. Tableau récapitulatif global

|Code OWASP|Vulnérabilité|Catégorie de risque|Contre-mesure principale|
|---|---|---|---|
|**API01**|Autorisation au niveau des objets rompue (_BOLA_)|Contrôle d'accès aux données|Vérification de propriété (_ownership_) sur chaque ID|
|**API02**|Authentification rompue|Gestion d'identité|Validation stricte des jetons, MFA, _rate limiting_|
|**API03**|Autorisation au niveau des propriétés (_BOPLA_)|Contrôle d'accès granulaire|DTO dédiés et filtrage strict des champs|
|**API04**|Consommation illimitée des ressources|Disponibilité et coûts|Quotas, pagination plafonnée, _rate limiting_|
|**API05**|Autorisation au niveau des fonctions (_BFLA_)|Contrôle d'accès aux actions|Vérification des rôles côté serveur et refus par défaut|
|**API06**|Accès sans restriction aux flux métiers|Logique métier / Automatisation|Protection anti-bot et règles métiers par compte|
|**API07**|Falsification de requête côté serveur (_SSRF_)|Cloisonnement réseau|_Allowlist_ d'URL et blocage des IP internes|
|**API08**|Mauvaise configuration de la sécurité|Infrastructure et déploiement|_Hardening_, CORS restrictif, erreurs génériques|
|**API09**|Gestion incorrecte des ressources|Gouvernance et cycle de vie|Inventaire vivant et retrait des versions obsolètes|
|**API10**|Consommation non sécurisée des API tierces|Intégrations externes|Validation et assainissement de toutes les entrées tiers|