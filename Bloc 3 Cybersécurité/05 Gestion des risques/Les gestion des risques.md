## 1. Définitions et concepts fondamentaux

La **gestion des risques** est le processus méthodique qui consiste à identifier, analyser, évaluer et traiter les risques, afin de réduire l'impact potentiel des menaces exploitant des vulnérabilités.

### Distinction entre Menace, Vulnérabilité et Risque

- **Menace :** Une intention malveillante ou un danger potentiel susceptible de nuire au système d'information (ex. : cybercriminel, incendie, panne matérielle).
    
- **Vulnérabilité :** Une faiblesse technique, humaine ou organisationnelle au sein d'un actif (ex. : logiciel non mis à jour, mot de passe faible, absence de sauvegarde).
    
- **Risque :** La possibilité qu'une menace exploite une vulnérabilité et cause un dommage réel à l'organisation ($\text{Risque} = \text{Menace} \times \text{Vulnérabilité} \times \text{Impact}$).

### Le principe d'arbitrage économique (Coût vs Valeur)

Il est impossible d'éliminer totalement les risques (« le risque zéro n'existe pas »). La gestion des risques vise à définir un **niveau de risque acceptable** en arbitrant entre la gravité d'un incident et le coût des mesures de sécurité :

> **Règle d'or :** Le coût d'un contrôle de sécurité ne doit jamais être supérieur à la valeur de l'actif ou de la ressource qu'il protège.

## 2. Les étapes du processus de gestion des risques

La gestion des risques est un **processus cyclique et continu** composé de 4 étapes opérationnelles encadrées par 2 activités transversales permanentes :

```
       ┌─────────────────────────────────────────────────────────┐
       ▼                                                         │
[1. Identification] ──> [2. Évaluation] ──> [3. Planification] ──> [4. Mise en œuvre]
       ▲                                                         │
       └──────────────── [5. Surveillance & Contrôle] <──────────┘
       
  ═══════════ [6. Communication & Documentation continues] ═══════════
```

1. **Identification des risques :** Recenser les actifs critiques et les événements susceptibles d'affecter les objectifs de l'organisation (menaces/risques négatifs, mais aussi opportunités/risques positifs).
    
2. **Évaluation des risques :** Estimer la probabilité d'occurrence et la gravité de chaque risque afin de les hiérarchiser. Cette étape combine deux approches complémentaires :
    
    - **L'analyse quantitative :** S'appuie sur des données numériques mesurables (coût financier d'une heure d'arrêt, valeur des données, perte de chiffre d'affaires) pour chiffrer l'impact et prioriser objectivement les investissements.
        
    - **L'analyse qualitative :** Classe les risques selon leur gravité perçue à partir de critères descriptifs (atteinte à l'image de marque, impact humain, retards opérationnels, non-conformité réglementaire).
        
3. **Planification du traitement :** Élaborer un plan d'action en choisissant la stratégie adaptée à chaque risque (atténuation, transfert, acceptation ou évitement).
    
4. **Mise en œuvre des mesures :** Déployer concrètement les contrôles techniques et organisationnels retenus.
    
5. **Surveillance et contrôle :** Vérifier en continu l'efficacité des protections en place et détecter l'apparition de nouvelles menaces ou vulnérabilités.
    
6. **Communication et documentation :** Informer régulièrement les parties prenantes et consigner l'ensemble des analyses, arbitrages et résultats pour garantir la traçabilité des décisions.
    

## 3. Étude de cas : Application web de billetterie de spectacle

Prenons l'exemple du développement d'une plateforme web permettant aux utilisateurs d'acheter des billets de spectacle en ligne.

### 3.1. Approche quantitative

- **Risques identifiés :**
    
    - Vol de la base de données clients (données personnelles et coordonnées).
        
    - Indisponibilité du serveur lors de l'ouverture d'une billetterie très attendue.
        
    - Fraude lors des transactions de paiement.
        
- **Cotation et calcul :** Attribution d'une note de `1` à `5` (ou `1` à `3`) pour la **Probabilité (**$P$**)** et l'**Impact (**$I$**)**, puis calcul du score :  
    $$\text{Niveau de risque} = \text{Probabilité} \times \text{Impact}$$
- **Priorisation :** Classement par score décroissant (ex. : le vol de données personnelles obtient un score supérieur à une panne ponctuelle en raison des sanctions RGPD et de la perte de confiance).
    
- **Besoins de sécurité déduits :** Chiffrement des données sensibles, architecture haute disponibilité et sauvegardes automatisées.
    

### 3.2. Approche qualitative

- **Risques identifiés :**
    
    - Mauvaise gestion des permissions (un utilisateur standard accède à des fonctions d'administration).
        
    - Exploitation de vulnérabilités logicielles dans le code de l'application (injections SQL, failles XSS).
        
- **Collecte d'informations (Entretiens parties prenantes) :**
    
    - _Développeurs :_ Inquiétudes sur la sécurité des bibliothèques tierces et les failles potentielles dans le code.
        
    - _Utilisateurs :_ Craintes concernant la confidentialité de leurs données personnelles et bancaires.
        
    - _Experts sécurité :_ Retour d'expérience sur les failles courantes des sites e-commerce.
        
- **Besoins de sécurité déduits :**
    
    - Réalisation d'audits de code et de tests d'intrusion (_pentests_).
        
    - Mise en place d'un contrôle d'accès strict (principe du moindre privilège) et d'une authentification multifacteur (MFA) pour les administrateurs.
        
    - Mises à jour régulières des systèmes et sensibilisation des équipes.
        

## 4. La matrice des risques

La **matrice des risques** est un outil visuel permettant de synthétiser l'évaluation et de prioriser les actions correctives.

_Échelle utilisée ci-dessous : `1 = Faible`, `2 = Moyen`, `3 = Élevé` (Score maximal =_ $3 \times 3 = 9$_)._

|   |   |   |   |   |
|---|---|---|---|---|
|**Risque identifié**|**Probabilité (P)**|**Impact (I)**|**Score (P×I)**|**Priorité d'action**|
|**Panne du serveur** (pic de trafic)|Élevée (3)|Élevé (3)|**9**|**Haute**|
|**Attaque par déni de service (DDoS)**|Moyenne (2)|Élevé (3)|**6**|**Moyenne**|
|**Fraude par carte de crédit**|Moyenne (2)|Élevé (3)|**6**|**Moyenne**|
|**Erreurs de codage / vulnérabilités**|Moyenne (2)|Moyen (2)|**4**|**Moyenne**|
|**Problèmes de performance**|Moyenne (2)|Moyen (2)|**4**|**Moyenne**|
|**Interruption d'un service tiers** (paiement)|Faible (1)|Élevé (3)|**3**|**Faible**|
|**Perte de données utilisateur**|Faible (1)|Élevé (3)|**3**|**Faible**|
|**Problèmes de compatibilité navigateur**|Faible (1)|Moyen (2)|**2**|**Faible**|

## 5. Les 4 stratégies de traitement des risques

Face à chaque risque évalué, l'organisation dispose de quatre options stratégiques :

|   |   |   |
|---|---|---|
|**Stratégie**|**Principe**|**Application au domaine informatique**|
|**1. Atténuer** _(Réduire)_|Mettre en place des mesures techniques et organisationnelles pour diminuer la probabilité ou l'impact du risque après analyse coûts/avantages.|Stratégie principale : pare-feu, chiffrement, sauvegardes, MFA, mises à jour, formation.|
|**2. Transférer** _(Partager)_|Faire porter tout ou partie de l'impact financier du risque à un tiers via un contrat ou une assurance.|Souscription d'une **cyber-assurance** (couvrant le vol de données, le ransomware, la perte d'exploitation et les frais de restauration) ou externalisation chez un hébergeur certifié. _Attention aux exclusions de garantie._|
|**3. Accepter** _(Assumer)_|Décider en connaissance de cause de ne pas agir lorsque le risque est faible ou que **le coût de la protection dépasse la valeur de l'actif**.|Tolérer un problème mineur de compatibilité navigateur sur d'anciennes versions plutôt que de redévelopper l'interface.|
|**4. Éviter** _(Éliminer)_|Supprimer totalement l'activité ou la technologie à l'origine du risque.|Souvent irréaliste en informatique (éviter tout cyber-risque reviendrait à débrancher les serveurs), mais applicable à une fonctionnalité trop risquée (ex. : refuser de stocker soi-même les numéros de carte bancaire en déléguant au prestataire de paiement).|

## 6. La réponse en cas d'attaque (Plan de réponse aux incidents)

Malgré les mesures préventives, un incident peut survenir. L'organisation doit disposer d'un **Plan de Réponse aux Incidents** définissant clairement les rôles, les responsabilités, les procédures et les outils à mobiliser :

1. **Identifier l'attaque :** Analyser les journaux d'événements (_logs_), le trafic réseau et les alertes des outils de sécurité. Réaliser un audit immédiat des comptes utilisateurs (recherche de comptes créés récemment, élévations de privilèges suspectes, comptes sans mot de passe).
    
2. **Isoler l'attaque :** Déconnecter du réseau les machines ou segments compromis pour stopper la propagation latérale de l'attaquant.
    
3. **Collecter les preuves :** Sauvegarder les journaux, captures d'écran et traces réseau de manière intègre pour l'investigation technique et les obligations légales.
    
4. **Communiquer avec transparence :**
    
    - _En interne :_ Informer les collaborateurs et diffuser des consignes claires (ex. : changement de mot de passe, vigilance).
        
    - _En externe :_ Notifier les autorités compétentes (CNIL sous 72h en cas de violation de données personnelles) et informer les clients concernés de manière officielle et directe.
        
5. **Récupérer les données et réparer les systèmes :** Restaurer les données à partir de sauvegardes saines, appliquer les correctifs de sécurité sur les failles exploitées et reconstruire les systèmes endommagés.
    
6. **Enquêter et vérifier l'absence de persistance :** Déterminer l'origine exacte de l'intrusion et contrôler minutieusement l'ensemble du système pour s'assurer que l'attaquant n'a laissé **aucune porte dérobée (**_**backdoor**_**)**.
    
7. **Tirer les enseignements (Retour d'expérience) :** Mettre à jour les procédures, corriger les failles organisationnelles et renforcer la surveillance continue pour éviter qu'un incident similaire ne se reproduise.