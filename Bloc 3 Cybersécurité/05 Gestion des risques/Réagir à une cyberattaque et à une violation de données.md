Lorsqu'une organisation subit une cyberattaque ou une violation de données personnelles, la rapidité, la méthode et le sang-froid des équipes déterminent l'ampleur des dégâts techniques, financiers et juridiques.

## 1. Les conditions préalables à une réaction efficace

On ne s'improvise pas gestionnaire de crise le jour d'une attaque. Une réaction optimale repose sur quatre piliers préparés en amont :

### 1. Maîtriser le cadre réglementaire

- **Le RGPD :** Connaître les obligations légales liées aux violations de données personnelles (notamment les articles 33 et 34 concernant les notifications).
    
- **Les réglementations sectorielles :** Identifier les lois spécifiques applicables au domaine d'activité de l'organisation (ex. : _Hébergement de Données de Santé_ dans le secteur médical, directives _DORA_ ou _PCI-DSS_ dans le secteur bancaire, réglementations de défense dans le secteur militaire, ou directive _NIS 2_ pour les entités essentielles).
    

### 2. Posséder de solides bases techniques en cybersécurité

Pour qualifier l'incident et crédibiliser les déclarations auprès des autorités (comme la CNIL), l'équipe technique doit maîtriser :

- **Les menaces, vulnérabilités et risques** propres au système d'information de l'entreprise.
    
- **Les typologies d'attaques** (ransomware, phishing, injection SQL, exfiltration de données, élévation de privilèges).
    
- **Les concepts de cryptographie** (chiffrement au repos et en transit, gestion des clés) : prouver que les données volées étaient fortement chiffrées permet souvent de démontrer l'absence de risque élevé pour les personnes concernées.

### 3. Être préparé opérationnellement

- **Connaître l'organisation :** Identifier les métiers critiques, leurs prérogatives, leurs obligations et les interlocuteurs clés (Direction, DPO, RSSI, service juridique, communication).
    
- **Disposer de checklists opérationnelles :** Avoir des procédures simples et préétablies permet de garder une ligne directrice claire, d'agir vite et de rassurer la cellule de crise.
    

### 4. Instaurer un climat de confiance et de sérénité

- Face à une crise majeure, les individus peuvent subir un état de **sidération** ou un stress intense qui altère leurs capacités cognitives et leur prise de décision.
    
- Le rôle du responsable de la gestion d'incident est d'apporter du calme et de la méthode, **sans ajouter de la crise à la crise**, afin de permettre aux équipes de réfléchir efficacement.

## 2. Les étapes clés de la réponse à incident

La réaction face à une attaque s'organise selon une chronologie rigoureuse en **5 phases** :

```
[1. Détection & Analyse] ──> [2. Endiguement] ──> [3. Notification légale (72h)]
                                                              │
[5. Retour d'expérience] <── [4. Éradication & Restauration] <┘
```

### Phase 1 : Détection, qualification et préservation des preuves

- **Détecter et confirmer l'incident :** Identifier rapidement la nature de l'attaque (_phishing_, _ransomware_, intrusion, fuite de données) et évaluer son ampleur initiale (systèmes affectés, services interrompus).
    
- **Collecter et préserver les preuves :** Sauvegarder immédiatement les traces techniques (journaux systèmes/logs, alertes SIEM/EDR, captures mémoire ou réseau) sans les altérer. Ces éléments sont indispensables pour l'investigation (_forensic_) et pour prouver la réalité des faits auprès des autorités ou de la justice.

### Phase 2 : Endiguement (Containment)

- **Isoler les systèmes affectés :** Couper la propagation de l'attaque en déconnectant les machines infectées du réseau (isolation logique/VLAN ou physique), tout en évitant d'éteindre brutalement les serveurs si cela détruit des preuves volatiles en mémoire vive.
    
- **Désactiver les accès compromis :** Révoquer les sessions actives, verrouiller les comptes utilisateurs ou administrateurs suspects, réinitialiser les mots de passe et renouveler les clés API ou certificats compromis.
    
- **Empêcher ou stopper l'exfiltration :** Bloquer les flux réseau sortants suspects au niveau du pare-feu afin de limiter la fuite de données sensibles (données personnelles, bancaires, propriété intellectuelle).

### Phase 3 : Investigation approfondie et obligations légales

- **Analyser la portée de l'attaque :** Déterminer avec précision quelles catégories de données ont été compromises (données d'identification, données sensibles, mots de passe, données financières) et combien de personnes sont touchées.
    
- **Identifier la source et le vecteur d'attaque :** Comprendre comment l'attaquant est entré (faille logicielle non corrigée, pièce jointe malveillante, identifiants volés) pour éviter toute réinfection.
    
- **Notifier la CNIL sous 72 heures (Art. 33 du RGPD) :**
    
    - _Point de départ du délai :_ Le compte à rebours de **72 heures** démarre à partir du moment où l'organisation dispose de **suffisamment d'éléments pour certifier** qu'une violation de données personnelles a bien eu lieu (et non dès la première alerte technique non confirmée).
        
    - _Contenu de la notification :_ Nature de la violation, catégories et nombre approximatif de personnes et d'enregistrements concernés, coordonnées du DPO, conséquences probables et mesures prises ou envisagées pour y remédier. _(Si toutes les informations ne sont pas encore disponibles, la notification peut se faire en plusieurs étapes)._
        
- **Informer les personnes concernées (Art. 34 du RGPD) :**
    
    - _Condition :_ Obligatoire uniquement lorsque la violation est susceptible d'engendrer un **risque élevé** pour les droits et libertés des individus (usurpation d'identité, fraude financière, atteinte à la réputation, divulgation de données de santé).
        
    - _Contenu du message :_ Communication claire et accessible décrivant la nature de l'incident, les risques encourus et les recommandations pratiques pour se protéger (changement de mot de passe, vigilance face au phishing, surveillance bancaire).
        
- **Informer les parties prenantes :** Prévenir la direction, les actionnaires, les partenaires commerciaux ou les clients B2B impactés, ainsi que l'assurance cyber le cas échéant.

### Phase 4 : Éradication et restauration

- **Appliquer les correctifs de sécurité :** Corriger la vulnérabilité exploitée (mise à jour des systèmes, reconfigurations, suppression des portes dérobées/_backdoors_).
    
- **Restaurer les systèmes affectés :** Remettre en production les serveurs et applications à partir de **sauvegardes saines et vérifiées**, uniquement après avoir acquis la certitude que la menace a été totalement écartée.
    
- **Surveiller étroitement les systèmes :** Mettre en place une surveillance renforcée après la remise en service pour détecter toute tentative de retour de l'attaquant.

### Phase 5 : Amélioration continue (Retour d'expérience)

- **Mener une revue post-incident (**_**RETEX**_**) :** Réunir la cellule de crise à froid pour analyser ce qui a bien fonctionné et ce qui a posé difficulté lors de la gestion de l'attaque.
    
- **Renforcer les protocoles et la sécurité :**
    
    - Mettre à jour le Plan de Continuité d'Activité (PCA) et les procédures de gestion de crise.
        
    - Déployer des contrôles supplémentaires (authentification multifacteur généralisée, segmentation réseau, outils de détection renforcés).
        
    - Sensibiliser et former régulièrement les collaborateurs aux nouveaux scénarios d'attaque.

## 3. Synthèse : Checklist réflexe en cas d'incident

|   |   |   |
|---|---|---|
|**Priorité**|**Action clé**|**Objectif**|
|**1. Immédiat**|Isoler la machine / le réseau et révoquer les accès compromis|Stopper la propagation et l'exfiltration|
|**2. Immédiat**|Sauvegarder les logs et alertes de sécurité|Préserver les preuves pour l'enquête|
|**3. Court terme**|Qualifier les données touchées et le niveau de risque|Évaluer l'impact réel sur les personnes|
|**4. Sous 72h**|Notifier la CNIL (si données personnelles compromises)|Respecter l'obligation légale (Art. 33 RGPD)|
|**5. Si risque élevé**|Informer individuellement les personnes concernées|Permettre aux victimes de se protéger (Art. 34)|
|**6. Moyen terme**|Corriger la faille, restaurer depuis des sauvegardes saines|Assurer un retour à la normale sécurisé|
|**7. Post-crise**|Réaliser un bilan (RETEX) et durcir la sécurité|Éviter la répétition de l'incident|

# 4 Cas concret :  Attaque par ransomware

Une attaque par _ransomware_ constitue généralement une **violation de données personnelles** (atteinte à la **disponibilité** par chiffrement/blocage, et potentiellement à la **confidentialité** en cas d'exfiltration préalable ou d'extorsion).

### Phase 1 : Détection, confinement et préservation des preuves (Immédiat — H0 à H4)

- **Alerter la cellule de crise** : prévenir immédiatement le RSSI/équipe IT, la direction générale, le DPO et le juriste.
    
- **Confiner sans détruire les traces** : isoler les postes, serveurs et segments réseau touchés (couper le Wi-Fi/VPN/accès réseau des machines compromises, révoquer les comptes/sessions à risque), **sans éteindre brutalement** les machines clés si cela fait perdre des preuves volatiles en mémoire, sauf impératif de sécurité immédiat validé techniquement.
    
- **Protéger les sauvegardes** : vérifier l'intégrité et l'isolement des sauvegardes (_offline_ / _immutable_ / cloisonnées) afin d'éviter qu'elles ne soient chiffrées ou supprimées à leur tour.
    
- **Ouvrir la _timeline_ et le registre d'incident** : noter chaque horodatage (détection, premiers symptômes, mesures prises, systèmes impactés) et figer les journaux (_logs_).
    

### Phase 2 : Qualification juridique et évaluation des risques (H2 à H24)

- **Identifier les données et personnes concernées** : déterminer quels périmètres sont touchés (clients, salariés, usagers, patients, prospects) et quelles catégories de données sont impliquées (données d'identification, financières, RH, santé, données sensibles).
    
- **Évaluer la double atteinte (disponibilité et confidentialité)** :
    
    - _Disponibilité_ : l'indisponibilité bloque-t-elle un service critique, un soin, une paie ou une activité ?
        
    - _Confidentialité_ : existe-t-il des indices d'exfiltration (messagerie, partage de fichiers, comptes compromis, revendication d'un groupe avec échantillon de données) ?
        
- **Qualifier le risque pour les droits et libertés** : analyser la gravité et la probabilité des impacts (usurpation d'identité, hameçonnage ciblé, chantage, préjudice financier ou moral). **Par prudence, si une exfiltration n'est pas exclue ou si l'indisponibilité a un impact réel, considérer qu'un risque existe tant qu'il n'est pas écarté.**
    
- **Inscrire au registre interne des violations (Art. 33.5)** : documenter les faits, les effets et les mesures, même si la notification CNIL est finalement jugée non requise.
    

### Phase 3 : Notification à la CNIL sous 72 heures (Au plus tard à H+72)

- **Respecter le délai de 72 heures (Art. 33.1)** : le point de départ court dès que l'organisme acquiert un degré de certitude raisonnable qu'un incident de sécurité a compromis des données personnelles.
    
- **Déposer une notification initiale si l'enquête n'est pas close (Art. 33.4)** : ne pas attendre la fin de l'investigation forensique pour notifier ; transmettre les éléments disponibles puis compléter par notifications échelonnées.
    
- **Préparer le contenu de la notification** :
    
    - Nature de la violation (_ransomware_, chiffrement, exfiltration éventuelle), date/heure de détection et systèmes concernés.
        
    - Catégories et volume approximatif de personnes concernées et d'enregistrements de données.
        
    - Coordonnées du DPO ou du point de contact.
        
    - Conséquences probables identifiées.
        
    - Mesures déjà prises ou envisagées pour contenir l'incident et en atténuer les effets (et motif d'un éventuel retard au-delà de 72 heures).
        

### Phase 4 : Information des personnes concernées et coordination (Dès que le risque élevé est caractérisé)

- **Notifier les personnes si risque élevé (Art. 34)** : informer les personnes concernées dans un langage clair et accessible lorsque la violation est susceptible d'engendrer un **risque élevé** pour leurs droits et libertés (ex. : fuite de données sensibles, identifiants, coordonnées bancaires ou éléments exposant à une usurpation d'identité ou un phishing ciblé).
    
- **Donner des consignes pratiques** : indiquer la nature de l'incident, les coordonnées du DPO/point de contact et les actions concrètes à mener (changement de mots de passe, vigilance accrue face aux mails/appels frauduleux, surveillance des comptes).
    
- **Gérer les sous-traitants et partenaires** : si l'attaque touche un sous-traitant, exiger les informations nécessaires sous 72 heures (Art. 33.2) ; si l'organisme est sous-traitant, alerter sans délai injustifié le responsable de traitement.
    

### Phase 5 : Remédiation, reprise d'activité et retour d'expérience (Post-crise)

- **Éradiquer et reconstruire sainement** : supprimer la persistance de l'attaquant, corriger la faille initiale (exposition externe, vulnérabilité, identifiants compromis), réinitialiser les mots de passe/clés/jetons et restaurer depuis des sauvegardes saines après contrôle d'intégrité.
    
- **Éviter le paiement de la rançon** : le paiement ne garantit ni le déchiffrement fiable ni la non-divulgation/non-réutilisation des données exfiltrées, et peut soulever des enjeux juridiques ou financiers majeurs.
    
- **Déposer plainte et clôturer le dossier** : conserver le récépissé de plainte (utile notamment vis-à-vis des assurances et autorités), transmettre les compléments d'information à la CNIL si nécessaire, et mettre à jour le registre, les mesures de sécurité (Art. 32) et les AIPD/procédures.