## 1. Nature de la notification et coordonnées de l'organisme

- **Type de notification :**
    
    - [ ] Notification initiale (dans les 72 heures suivant la découverte)
        
    - [ ] Notification complémentaire (référence du dossier initial : `[Numéro de dossier CNIL]`)
        
    - [ ] Notification finale / complète
        
- **Identité du responsable de traitement :**
    
    - Dénomination sociale / Raison sociale : `[Nom de l'organisme]`
        
    - Numéro SIRET / SIREN : `[Numéro SIRET]`
        
    - Secteur d'activité : `[Secteur d'activité]`
        
    - Adresse du siège : `[Adresse complète]`
        
- **Point de contact pour la CNIL (DPO ou référent) :**
    
    - Nom et prénom : `[Nom et prénom du DPO ou référent]`
        
    - Fonction : `[Délégué à la Protection des Données / RSSI / Directeur Juridique]`
        
    - Téléphone direct : `[Numéro de téléphone]`
        
    - Adresse e-mail : `[Adresse e-mail dédiée]`
        
- **Implication d'un sous-traitant (le cas échéant) :**
    
    - L'incident trouve-t-il son origine chez un sous-traitant ? `[Oui / Non]`
        
    - Si oui, identité du sous-traitant et date à laquelle il vous a notifié l'incident : `[Nom du sous-traitant – JJ/MM/AAAA à HH:MM]`
        

## 2. Chronologie et circonstances de l'incident

- **Date et heure de début estimées de l'incident :** `[JJ/MM/AAAA à HH:MM]` _(ou "En cours d'investigation forensique")_
    
- **Date et heure de constatation (prise de connaissance) :** `[JJ/MM/AAAA à HH:MM]`
    
- **Justification en cas de dépassement du délai de 72 heures (Art. 33.1) :**
    
    - `[À compléter uniquement si la notification intervient plus de 72h après la constatation — ex. : isolement d'urgence des systèmes critiques d'infrastructure et mobilisation des équipes pour identifier le périmètre exact des bases de données affectées.]`
        
- **Nature de la violation de données :**
    
    - [ ] Atteinte à la **disponibilité** (chiffrement de fichiers, bases de données ou serveurs rendant les données inaccessibles)
        
    - [ ] Atteinte à la **confidentialité** (exfiltration confirmée ou suspectée de données avant chiffrement / double extorsion)
        
    - [ ] Atteinte à l'**intégrité** (altération ou suppression de données ou de sauvegardes)
        
- **Description factuelle et technique de l'incident :**
    
    > Le `[JJ/MM/AAAA à HH:MM]`, nos équipes informatiques / notre prestataire de sécurité ont détecté l'exécution d'un logiciel rançongiciel (`[Nom de la souche/variante si identifiée, ex. LockBit, Akira, etc., ou "souche en cours d'identification"]`) sur `[préciser le périmètre : serveurs de fichiers, serveurs applicatifs, postes de travail, environnement virtualisé]`.
    > 
    > Le vecteur d'intrusion initial identifié est `[ex. : compromission d'un compte VPN sans MFA / exploitation d'une vulnérabilité sur un équipement exposé / pièce jointe malveillante — ou "en cours d'analyse par notre prestataire CSIRT"]`.
    > 
    > À ce stade des investigations :
    > 
    > - **Concernant la disponibilité :** `[Préciser si les sauvegardes sont intactes et le délai estimé de restauration]`.
    >     
    > - **Concernant la confidentialité :** `[Préciser s'il existe des traces d'exfiltration dans les journaux réseau, une demande de rançon mentionnant un vol de données, ou si l'exfiltration n'est pas confirmée à ce stade]`.
    >     
    

## 3. Données personnelles et personnes concernées

### Catégories de données touchées

- [ ] Données d'identification (nom, prénom, adresse postale, e-mail, téléphone)
    
- [ ] Données relatives à la vie personnelle / professionnelle (situation familiale, CV, poste)
    
- [ ] Données économiques et financières (RIB/IBAN, factures, données de paie, transactions)
    
- [ ] Données de connexion et d'accès (identifiants, mots de passe chiffrés/en clair, logs)
    
- [ ] Numéro de Sécurité Sociale (NIR)
    
- [ ] Données sensibles (Art. 9) : `[Préciser : données de santé, opinions politiques, appartenance syndicale, données biométriques, etc.]`
    
- [ ] Données relatives à des infractions ou condamnations (Art. 10)
    
- [ ] Autres : `[Préciser]`
    

### État de protection des données au moment de l'attaque

- Les données compromises étaient-elles protégées par un chiffrement fort ou pseudonymisées avant l'attaque ?
    
    - `[Oui / Non / Partiellement — préciser le mécanisme, ex. : chiffrement au repos BitLocker/AES-256, et préciser si l'attaquant a compromis un compte ayant accès aux données en clair]`.
        

### Personnes concernées et volumétrie (approximative)

- **Catégories de personnes concernées :**
    
    - [ ] Clients / Usagers / Patients
        
    - [ ] Salariés / Anciens salariés / Candidats
        
    - [ ] Fournisseurs / Partenaires / Contacts commerciaux
        
    - [ ] Personnes vulnérables (mineurs, personnes âgées, patients)
        
- **Nombre approximatif de personnes concernées :** `[Nombre exact ou fourchette estimée, ex. : entre 5 000 et 8 000 personnes]`
    
- **Nombre approximatif d'enregistrements (fichiers/lignes) concernés :** `[Estimation du volume de fichiers ou d'enregistrements]`
    

## 4. Conséquences probables de la violation

- **Évaluation de la gravité des conséquences pour les personnes :**
    
    - [ ] Négligeable
        
    - [ ] Limitée
        
    - [ ] Importante
        
    - [ ] Maximale
        
- **Nature des risques identifiés pour les droits et libertés :**
    
    - [ ] Indisponibilité temporaire d'un service essentiel ou retard dans la prise en charge (soins, versement de prestations/salaires, exécution de contrats)
        
    - [ ] Réception de messages d'hameçonnage (_phishing_) ciblés ou d'arnaques par ingénierie sociale
        
    - [ ] Usurpation d'identité ou fraude financière (si IBAN / pièces d'identité / NIR exposés)
        
    - [ ] Compromission d'autres comptes en ligne (si mots de passe exposés)
        
    - [ ] Chantage, extorsion ou atteinte à la réputation (si publication des données sur un site de fuite)
        
    - [ ] Autre : `[Préciser]`
        

## 5. Mesures prises et envisagées

### Mesures techniques de confinement et de remédiation

- **Confinement immédiat :** Isolement des serveurs et postes compromis du réseau, coupure des accès distants (VPN) et blocage des flux sortants suspects le `[JJ/MM/AAAA à HH:MM]`.
    
- **Gestion des accès :** Réinitialisation globale des mots de passe administrateurs et utilisateurs, révocation des jetons de session et généralisation de l'authentification multifacteur (MFA).
    
- **Investigation :** Mandatement d'un prestataire spécialisé en réponse à incident (`[Nom du prestataire CSIRT/SOC, si applicable]`) pour l'analyse forensique et la recherche d'éventuelles traces d'exfiltration.
    
- **Restauration :** Vérification de l'intégrité des sauvegardes hors ligne (_offline_ / immuables) et reconstruction progressive des serveurs sur une infrastructure assainie.
    
- **Mesures préventives complémentaires :** Application des correctifs de sécurité critiques, durcissement de la segmentation réseau et renforcement de la surveillance EDR/SOC.
    

### Communication aux personnes concernées (Article 34)

- **Une communication directe aux personnes concernées est-elle prévue ?**
    
    - [ ] **Oui**, la violation engendre un risque élevé :
        
        - Date d'information (ou date prévue) : `[JJ/MM/AAAA]`
            
        - Canal utilisé : `[E-mail individuel / Courrier postal / Espace client]`
            
        - Contenu : Description claire de l'incident, nature des données concernées, recommandations pratiques (vigilance _phishing_, changement de mots de passe) et coordonnées du DPO.
            
    - [ ] **En cours d'évaluation**, dans l'attente des résultats de l'analyse forensique sur la réalité d'une exfiltration de données.
        
    - [ ] **Non**, car le risque n'est pas considéré comme élevé au regard de l'article 34.3 : `[Justifier précisément : ex. absence démontrée d'exfiltration, données déjà chiffrées avec clé non compromise, et restauration rapide sans impact critique]`.
        

### Autres démarches effectuées

- [ ] Dépôt de plainte auprès des services de police / gendarmerie (`[Date et service saisi]`)
    
- [ ] Signalement auprès de l'ANSSI / CERT-FR / CSIRT régional (`[Date]`)
    
- [ ] Notification à d'autres autorités de contrôle européennes (si traitement transfrontalier — préciser l'autorité chef de file)
    

### Points de vigilance lors de la saisie sur le portail CNIL

1. **Ne pas attendre d'avoir toutes les réponses techniques** pour envoyer la notification initiale si le délai de 72 heures approche : cochez « Notification initiale » et indiquez clairement les éléments en cours d'investigation.
    
2. **Conserver une copie horodatée** (PDF) de chaque déclaration soumise sur le téléservice pour l'annexer à votre **registre interne des violations de données** (Article 33.5).