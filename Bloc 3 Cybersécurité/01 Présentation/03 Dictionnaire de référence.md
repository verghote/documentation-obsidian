
Ce lexique regroupe l'ensemble des notions indispensables à maîtriser pour comprendre, analyser et sécuriser un système d'information. Chaque concept est illustré par des exemples concrets issus de situations réelles (personnelles et professionnelles).

## 1. Les 4 piliers de la sécurité (Critères DICT)

Toute politique de sécurité informatique repose sur quatre propriétés fondamentales que l'on cherche à garantir pour chaque donnée ou service :

### Confidentialité (C)

- **Définition :** Garantie que l'information n'est accessible, lisible et compréhensible **que par les personnes ou systèmes autorisés**.
    
- **Mécanismes associés :** Chiffrement (AES, TLS), contrôle d'accès, gestion des permissions, authentification forte.
    
- **Exemples concrets :**
    
    - Le dossier médical d'un patient ne doit être consultable que par le patient et son médecin traitant.
        
    - Les mots de passe stockés en base de données sont hachés et salés afin qu'un administrateur ou un pirate ne puisse pas les lire en clair.
        
    - _Atteinte à la confidentialité :_ Fuite de la base de données clients d'un site e-commerce sur le dark web.
        

### Intégrité (I)

- **Définition :** Garantie que les données et les systèmes n'ont pas été **modifiés, altérés ou détruits de manière non autorisée ou accidentelle**, et qu'ils restent exacts et complets.
    
- **Mécanismes associés :** Fonctions de hachage (SHA-256), signatures numériques, contrôles de saisie, gestion des versions, droits en écriture restreints.
    
- **Exemples concrets :**
    
    - Lors d'un virement bancaire en ligne, le montant et l'IBAN du bénéficiaire ne doivent pas pouvoir être modifiés en cours de route par un pirate.
        
    - Un téléchargement de logiciel est accompagné d'une empreinte SHA-256 permettant de vérifier que le fichier n'a pas été altéré par un virus.
        
    - _Atteinte à l'intégrité :_ Modification frauduleuse des notes d'un étudiant dans l'ENT de l'établissement.
        

### Disponibilité (D)

- **Définition :** Garantie que les systèmes, les applications et les données sont **accessibles et utilisables au moment voulu** par les utilisateurs légitimes.
    
- **Mécanismes associés :** Sauvegardes régulières, redondance des serveurs (load balancing), onduleurs, protection anti-DDoS, Plan de Reprise d'Activité (PRA).
    
- **Exemples concrets :**
    
    - Une plateforme de billetterie en ligne doit rester accessible même lorsque 50 000 personnes se connectent simultanément à l'ouverture des ventes.
        
    - Le serveur d'un hôpital doit fonctionner 24h/24 pour permettre l'accès aux dossiers des patients aux urgences.
        
    - _Atteinte à la disponibilité :_ Un ransomware chiffre tous les fichiers d'une entreprise, bloquant totalement son activité pendant plusieurs jours.
        

### Traçabilité / Preuve / Non-répudiation (T)

- **Définition :** Capacité à **enregistrer, dater et attribuer de manière fiable toute action** effectuée sur un système, afin de pouvoir reconstituer les événements (audit, enquête) et d'empêcher un acteur de nier avoir réalisé une action (_non-répudiation_).
    
- **Mécanismes associés :** Journalisation (_logs_), horodatage sécurisé, signature électronique qualifiée, vidéosurveillance des salles serveurs.
    
- **Exemples concrets :**
    
    - Conserver l'historique des connexions (adresse IP, identifiant, heure exacte) pour prouver qui a supprimé une table dans la base de données.
        
    - Signer électroniquement un contrat ou valider un paiement bancaire via son application mobile (3D Secure) empêche le client de prétendre qu'il n'est pas à l'origine de l'opération.
        

## 2. L'équation du risque : Menace, Vulnérabilité, Conséquence et Risque

Pour analyser la sécurité d'un système, il est essentiel de ne pas confondre ces quatre notions interdépendantes :

$$\text{Risque} = \text{Menace} + \text{Vulnérabilité} + \text{Conséquence (Impact)}$$

> **Règle logique :** Un risque n'existe que si une menace peut exploiter une vulnérabilité pour provoquer une conséquence :
> 
> - Pas de menace $\implies$ Pas de risque.
>     
> - Pas de vulnérabilité $\implies$ Pas de risque.
>     

### Actif (ou Bien essentiel)

- **Définition :** Tout élément ayant de la valeur pour l'individu ou l'organisation et nécessitant une protection.
    
- **Exemples concrets :** Base de données clients, code source d'une application, serveur de production, réputation de l'entreprise, compte bancaire personnel, boîte mail.
    

### Menace

- **Définition :** Une intention malveillante, un événement ou un danger potentiel susceptible de causer un dommage à un actif. La menace est **externe à la faiblesse** du système.
    
- **Exemples concrets :**
    
    - **Phishing (hameçonnage) et hameçonnage bancaire :** Envoi de faux e-mails imitant une banque ou un service officiel pour piéger l'utilisateur.
        
    - **Ingénierie sociale :** Manipulation psychologique d'une personne pour lui soutirer des informations confidentielles (ex. : faux technicien support au téléphone).
        
    - **Attaques techniques :** Installation de logiciels espions (_spywares_) ou malwares, interception de données (_keylogger_ enregistrant les frappes clavier, attaque _Man-in-the-Middle_).
        
    - **Compromission et propagation :** Piratage de compte (e-mail, cloud, e-commerce), intrusion dans les messageries, vol de carnet d'adresses, utilisation d'un compte compromis pour diffuser des arnaques ou propager des malwares aux contacts.
        
    - **Exploitation d'environnement :** Vol ou fuite de données personnelles, écoute sur des réseaux Wi-Fi publics non sécurisés, tests automatisés de mots de passe recyclés (_credential stuffing_).
        

### Vulnérabilité

- **Définition :** Une faiblesse, une faille ou un défaut dans la conception, la configuration ou l'utilisation d'un système, d'un logiciel ou d'un comportement humain, **exploitable par une menace**.
    
- **Exemples concrets :**
    
    - **Gestion des identifiants :** Mot de passe faible (`123456`, `0000`), réutilisation des mêmes identifiants sur plusieurs comptes, absence de double authentification (2FA / MFA).
        
    - **Hygiène numérique :** Absence de verrouillage de session lorsqu'on quitte son poste, téléchargement d'applications non vérifiées, connexion à des réseaux Wi-Fi publics non sécurisés sans VPN.
        
    - **Défauts techniques et organisationnels :** Absence de protection matérielle ou logicielle sur le poste de travail (antivirus/pare-feu désactivé, OS obsolète), absence de chiffrement des données sensibles, négligence dans la gestion des accès (droits administrateur laissés à un stagiaire), mauvais paramétrage de confidentialité (compartiment cloud laissé public).
        

### Conséquence (Impact)

- **Définition :** Ce qui se produit concrètement lorsque la menace parvient à exploiter la vulnérabilité (le dommage subi).
    
- **Exemples concrets :**
    
    - **Impacts sur l'identité et l'image :** Création de faux comptes, diffusion de fausses informations, atteinte à la réputation, propagation de phishing/arnaques à vos proches (portant atteinte à leur sécurité et à votre image).
        
    - **Impacts financiers et opérationnels :** Utilisation frauduleuse de services payants, achats ou actions effectués au nom de la victime, perte financière importante, blocage de compte.
        
    - **Impacts sur les données et la personne :** Divulgation d'informations sensibles, harcèlement ou chantage (extorsion).
        
    - **Impacts commerciaux :** Perte de clients, perte de confiance durable des clients et des partenaires.
        

### Risque

- **Définition :** La probabilité qu'une menace exploite une vulnérabilité et entraîne une conséquence dommageable.
    
- **Exemples concrets au niveau personnel :**
    
    - **Usurpation d'identité :** Un pirate récupère vos pièces d'identité via un phishing (menace) sur votre boîte mail sans 2FA (vulnérabilité) et ouvre des crédits à votre nom (conséquence).
        
    - **Accès illégitime aux comptes bancaires :** Réalisation de virements frauduleux et utilisation frauduleuse des moyens de paiement.
        
    - **Atteinte à la vie privée et au secret des correspondances :** Lecture et diffusion de messages ou photos privés.
        
    - **Risque de rebond sur l'entourage :** Vos contacts sont ciblés par des arnaques perpétrées en votre nom depuis votre messagerie piratée.
        
- **Exemples concrets au niveau professionnel :**
    
    - **Risque de vol de données personnelles (Confidentialité) :** Fuite du fichier clients entraînant une notification obligatoire à la CNIL.
        
    - **Risque de panne du serveur (Disponibilité) :** Interruption du site e-commerce pendant les soldes.
        
    - **Risque financier :** Fraude lors des transactions, perte de chiffre d'affaires, coût humain et financier de remise en service du système.
        
    - **Risque juridique et réglementaire :** Amendes administratives (RGPD), plaintes de clients ou partenaires.
        
    - **Impact réputationnel :** Perte de confiance du marché et dégradation de l'image de marque.
        

## 3. Panorama des principales cyberattaques

|   |   |   |
|---|---|---|
|**Terme**|**Définition**|**Exemple concret**|
|**Ransomware** _(Rançongiciel)_|Logiciel malveillant qui chiffre les fichiers d'un système et exige le paiement d'une rançon en échange de la clé de déchiffrement.|Un employé ouvre une pièce jointe piégée ; tout le réseau de l'hôpital est paralysé et chiffré.|
|**DDoS** _(Déni de service distribué)_|Saturation volontaire d'un serveur ou d'un réseau par un afflux massif de requêtes provenant de milliers de machines compromises (_botnet_) pour le rendre inaccessible.|Un site gouvernemental ou bancaire devient inaccessible pendant plusieurs heures sous l'effet de millions de connexions simultanées.|
|**Injection SQL (SQLi)**|Insertion de code SQL malveillant dans un champ de formulaire non sécurisé afin de manipuler la base de données.|Saisir `' OR '1'='1` dans un formulaire de connexion mal codé pour contourner l'authentification ou extraire la table `utilisateur`.|
|**XSS** _(Cross-Site Scripting)_|Injection de code JavaScript malveillant dans une page web légitime, qui sera ensuite exécuté par le navigateur des autres visiteurs.|Un attaquant poste un commentaire contenant un script qui vole le cookie de session de tous les utilisateurs lisant l'article.|
|**Man-in-the-Middle (MitM)** _(Homme du milieu)_|Interception secrète des communications entre deux parties qui croient dialoguer directement entre elles.|Sur un Wi-Fi public gratuit dans un café, un pirate intercepte les identifiants envoyés sur un site web non chiffré (`HTTP`).|
|**Keylogger** _(Enregistreur de frappe)_|Logiciel ou dispositif matériel espion qui enregistre toutes les touches tapées sur un clavier.|Un malware installé discrètement sur un ordinateur enregistre les identifiants bancaires et les envoie à l'attaquant.|
|**Brute Force / Credential Stuffing**|_Brute force :_ tester toutes les combinaisons possibles de mots de passe. _Credential stuffing :_ tester automatiquement des couples email/mot de passe volés sur d'autres sites.|Un robot teste 100 000 mots de passe issus d'une fuite précédente sur un portail web et accède aux comptes des utilisateurs qui recyclent leurs mots de passe.|
|**Zero-Day** _(Vulnérabilité jour zéro)_|Faille de sécurité récemment découverte pour laquelle l'éditeur du logiciel n'a pas encore publié de correctif (_patch_).|Des pirates exploitent une faille inconnue dans un navigateur web avant même que Microsoft ou Google ne puisse la corriger.|
|**Backdoor** _(Porte dérobée)_|Accès secret laissé volontairement ou installé par un attaquant dans un système pour pouvoir y revenir discrètement plus tard.|Après une intrusion, un pirate crée un compte administrateur caché pour conserver un accès même si la faille initiale est corrigée.|

## 4. Cryptographie et mécanismes de défense

### Authentification, Autorisation et Identification (AAA)

- **Identification :** Déclarer qui l'on est (ex. : saisir son adresse e-mail ou son identifiant `j.dupont`).
    
- **Authentification :** Prouver que l'on est bien celui que l'on prétend être (ex. : saisir son mot de passe, scanner son empreinte digitale).
    
- **Autorisation (Contrôle d'accès) :** Définir ce que l'utilisateur authentifié a le droit de faire (ex. : lire un fichier, mais interdiction de le supprimer).

### Authentification Multifacteur (MFA / 2FA)

- **Définition :** Vérification de l'identité combinant au moins **deux facteurs de catégories différentes** parmi :
    
    1. _Ce que je sais_ (mot de passe, code PIN).
        
    2. _Ce que je possède_ (téléphone recevant une notification, clé physique YubiKey).
        
    3. _Ce que je suis_ (biométrie : empreinte digitale, reconnaissance faciale).
        
- **Exemple concret :** Saisir son mot de passe puis valider la connexion sur son application bancaire mobile.
    

### Chiffrement (Symétrique et Asymétrique)

- **Définition :** Procédé mathématique transformant des données lisibles (_texte clair_) en données illisibles (_texte chiffré_) à l'aide d'une clé. L'opération est **réversible** pour celui qui possède la clé de déchiffrement.
    
    - _Chiffrement symétrique (ex. AES-256) :_ La même clé sert à chiffrer et déchiffrer (rapide, idéal pour chiffrer un disque dur ou une base de données).
        
    - _Chiffrement asymétrique (ex. RSA, ECDSA) :_ Utilise une **clé publique** (diffusée à tous pour chiffrer) et une **clé privée** (gardée secrète pour déchiffrer). Base du protocole HTTPS.
        

### Hachage (Hash), Sel (Salt) et Poivre (Pepper)

- **Hachage (ex. SHA-256, bcrypt, Argon2id) :** Fonction mathématique **à sens unique** (irréversible) transformant une donnée de taille quelconque en une empreinte de taille fixe. Impossible de retrouver le mot de passe d'origine par calcul inverse.
    
- **Sel (**_**Salt**_**) :** Chaîne aléatoire unique générée pour chaque utilisateur et ajoutée au mot de passe avant hachage pour contrer les tables arc-en-ciel.
    
- **Poivre (**_**Pepper**_**) :** Secret applicatif stocké hors de la base de données, ajouté au mot de passe avant hachage pour protéger les mots de passe faibles même en cas de vol de la base.
    

### Pare-feu (Firewall) et VPN

- **Pare-feu :** Dispositif matériel ou logiciel qui filtre le trafic réseau entrant et sortant selon des règles de sécurité prédéfinies (ex. : bloquer tous les ports sauf le port `443` HTTPS).
    
- **VPN (**_**Virtual Private Network**_**) :** Tunnel chiffré créé entre un appareil et un serveur distant, protégeant les données en transit notamment sur les réseaux publics non sécurisés.
    

### Sauvegarde (Backup) et règle du 3-2-1

- **Définition :** Copie de sécurité des données permettant de les restaurer après une panne, une erreur humaine ou un ransomware.
    
- **Exemple concret (Règle du 3-2-1) :** Conserver **3** copies des données, sur **2** supports différents, dont **1** copie hors site et déconnectée du réseau (_offline_ / immuable) pour résister aux ransomwares.
    

## 5. Gouvernance, RGPD et Résilience

- **Principe du moindre privilège :** Accorder à chaque utilisateur ou programme uniquement les droits strictement nécessaires à l'accomplissement de sa tâche (ex. : le compte SQL utilisé par le site web ne doit pas avoir le droit `DROP DATABASE`).
    
- **Security / Privacy by Design :** Intégrer la sécurité et la protection des données personnelles dès la conception d'un projet informatique, et non comme un correctif de dernière minute.
    
- **RGPD (Règlement Général sur la Protection des Données) :** Règlement européen encadrant le traitement des données personnelles, imposant notamment la minimisation des données, le consentement, la sécurité des traitements et la notification des violations à la CNIL sous **72 heures**.
    
- **DPO (**_**Data Protection Officer**_**) :** Délégué à la Protection des Données, chargé de piloter la conformité RGPD au sein de l'organisme.
    
- **RSSI (**_**Responsable de la Sécurité des Systèmes d'Information**_**) :** Chef d'orchestre de la politique de cybersécurité technique et organisationnelle de l'entreprise.
    
- **PCA / PRA (**_**Plan de Continuité / Plan de Reprise d'Activité**_**) :** Ensemble des procédures permettant à une entreprise de maintenir son activité en mode dégradé pendant une crise (PCA) ou de redémarrer son informatique après un sinistre majeur (PRA).
    
- **Pentest (**_**Test d'intrusion**_**) :** Simulation d'attaque réalisée par des experts autorisés (_hackers éthiques_) pour identifier les vulnérabilités d'un système avant les cybercriminels.