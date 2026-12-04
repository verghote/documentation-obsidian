## 1. Documents socles exigés lors d'un contrôle de la CNIL

Un contrôleur de la CNIL vérifie généralement l'articulation entre la réalité des traitements, les engagements pris envers les personnes et la sécurité mise en œuvre.

### Gouvernance, cartographie et analyses

- **Registre des activités de traitement** (Art. 30.1) et, le cas échéant, **registre des catégories d'activités de traitement** pour les sous-traitants (Art. 30.2).
    
- **Preuve de désignation du DPO** (Art. 37) et documents attestant de son indépendance, de ses moyens et de son implication dans les dossiers (Art. 38).
    
- **Analyses d'impact relatives à la protection des données (AIPD / DPIA)** (Art. 35) pour tout traitement susceptible d'engendrer un risque élevé, ainsi que la trace de l'avis du DPO et des éventuelles consultations préalables de la CNIL (Art. 36).
    
- **Cartographie des flux de données** et **politique générale de protection des données** (notice interne / externe).
    
- **Justificatifs des bases légales** (intérêt légitime documenté via une balance des intérêts, exécution contractuelle, obligation légale).
    

### Information, consentement et droits des personnes

- **Mentions d'information et politiques de confidentialité** (Art. 12, 13 et 14) : formulaires de collecte, pages web, contrats, notices RH, bandeaux/CMP cookies et traceurs.
    
- **Modèles de recueil du consentement et preuves du consentement** (Art. 7) : horodatage, périmètre exact, preuve du caractère libre, spécifique, éclairé et univoque, ainsi que modalités de retrait.
    
- **Procédures internes d'exercice des droits** (accès, rectification, effacement, limitation, portabilité, opposition — Art. 15 à 22) et **registre / historique des demandes traitées** (dates de réception, vérifications d'identité, réponses, éventuelles prolongations de délai).
    

### Sous-traitance et transferts hors UE

- **Contrats et avenants de sous-traitance** (Art. 28.3) comportant les clauses obligatoires (instructions documentées, confidentialité, sécurité, assistance aux violations/droits, sort des données en fin de contrat, audit) et la liste des sous-traitants ultérieurs validés.
    
- **Encadrement des transferts hors Union européenne / EEE** (Chapitre V, Art. 44 à 49) : Clauses Contractuelles Types (CCT / SCC) signées et _Transfer Impact Assessments_ (TIA), Règles d'Entreprise Contraignantes (BCR), décisions d'adéquation ou dérogations dûment justifiées.
    

### Sécurité des données (Article 32)

- **Politique de sécurité des systèmes d'information (PSSI)** et procédures opérationnelles (habilitations, gestion des accès et mots de passe, sauvegardes, chiffrement, pseudonymisation/anonymisation, mises à jour/correctifs).
    
- **Preuves d'application effective** : matrices de droits d'accès (principe du moindre privilège), revues d'habilitations, rapports d'audits/pentests, politique de conservation et d'archivage/suppression effective.
    

## 2. Documents spécifiques en cas d'incident (fuite, _ransomware_, attaque)

Lors d'une violation de données (atteinte à la **confidentialité**, à l'**intégrité** ou à la **disponibilité**, comme un _ransomware_ chiffrant des bases ou des sauvegardes), l'organisme doit gérer trois volets : la documentation interne, la notification à la CNIL et l'information des personnes.

### Documentation interne obligatoire (Article 33.5)

- **Registre interne des violations de données** : doit recenser **toutes** les violations (y compris celles non notifiées à la CNIL faute de risque pour les droits et libertés). Il précise les faits, les effets, les catégories et volumes approximatifs de personnes et d'enregistrements concernés, ainsi que les mesures prises.
    
- **Analyse de risque documentée** : justification écrite de l'évaluation du risque pour les droits et libertés (nature et sensibilité des données, facilité d'identification, vulnérabilité des personnes, caractère chiffré/incompréhensible des données).
    

### Notification à la CNIL sous 72 heures (Article 33)

Lorsque la violation est susceptible d'engendrer un risque pour les droits et libertés, elle doit être notifiée à la CNIL via le téléservice dédié au plus tard **72 heures** après en avoir pris connaissance. Si l'enquête n'est pas terminée, une **notification initiale** suivie de **notifications complémentaires échelonnées** est prévue (Art. 33.4).

Les éléments à fournir à la CNIL incluent :

- **Nature de la violation** : type d'incident (exfiltration, _ransomware_, accès non autorisé, perte/suppression), date/heure de détection, périmètre technique et catégories/nombre approximatif de personnes et d'enregistrements concernés.
    
- **Point de contact** : coordonnées du DPO ou d'un autre point de contact référent.
    
- **Conséquences probables** : impacts potentiels pour les personnes (usurpation d'identité, phishing ciblé, chantage, blocage d'activité ou de soins).
    
- **Mesures prises ou envisagées** : confinement, révocation des accès/clés, restauration des sauvegardes, renforcement de la sécurité, et **justification d'un éventuel dépassement des 72 heures**.
    

### Information des personnes concernées (Article 34)

- **Modèles / textes des communications** adressées aux personnes lorsque la violation présente un **risque élevé**, ainsi que la preuve de leur diffusion (ou la justification des exemptions légales, par exemple si des mesures de protection rendent les données incompréhensibles ou si l'effort serait disproportionné avec mesures de substitution).
    

### Pièces techniques et d'investigation demandées lors d'un contrôle post-incident

En cas de contrôle suite à une cyberattaque ou une fuite, la CNIL demande fréquemment d'appuyer les déclarations par des éléments factuels :

- **Chronologie détaillée de l'attaque** (_timeline_ : compromission initiale, mouvement latéral, exfiltration ou chiffrement, détection, confinement).
    
- **Journaux techniques (_logs_) et traces d'investigation forensique** (rapports SOC/CSIRT ou prestataire de réponse à incident, indicateurs de compromission — IoC — dans la limite des règles de sécurité).
    
- **Architecture réseau et flux** (schémas, segmentation, exposition internet, VPN/MFA, politique de sauvegarde et tests de restauration).
    
- **Échanges avec les sous-traitants** : alertes reçues des sous-traitants (Art. 33.2) et instructions données.
    
- **Suites judiciaires / réglementaires le cas échéant** : récépissé de plainte (notamment en cas de _ransomware_ ou extorsion) ou autres notifications sectorielles.
    

## 3. Synthèse pratique pour se préparer

- **Conserver un dossier de preuve à jour** : regrouper registre, AIPD, contrats sous-traitants, mentions d'information, politiques de sécurité et registre des violations dans un espace accessible et versionné.
    
- **Tester la réactivité « 72 heures »** : disposer d'une procédure de gestion de crise claire identifiant qui qualifie le risque, qui rédige la notification CNIL et qui valide la communication aux personnes.