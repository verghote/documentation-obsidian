La cybersécurité repose sur une approche en **défense en profondeur** : multiplier les barrières techniques, organisationnelles, physiques et humaines afin qu'une seule défaillance ne compromette pas l'ensemble du système. Ce guide synthétise les bonnes pratiques applicables en entreprise, au niveau personnel, sur les dispositifs physiques et dans les deux contextes.

## 1. Bonnes pratiques au niveau de l'entreprise

### 1.1. Sécurité physique et environnementale

- **Restreindre et contrôler l'accès aux locaux sensibles :** Limiter l'accès aux salles serveurs, baies de brassage et locaux réseau aux seules personnes habilitées (badges nominatifs, registres d'entrée).
    
- **Surveiller les accès physiques :** Déployer des dispositifs de détection et de dissuasion (caméras de vidéosurveillance, alarmes d'intrusion, contrôle des entrées).
    
- **Protéger contre les sinistres matériels et environnementaux :** Installer des systèmes adaptés (détection et extinction d'incendie non conductrices, onduleurs et groupes électrogènes de secours, climatisation et régulation thermique des salles serveurs).

### 1.2. Gestion des identités, des accès et des ressources humaines

- **Appliquer le principe du moindre privilège :** Attribuer à chaque compte utilisateur, administrateur ou service uniquement les droits strictement nécessaires à ses missions, en segmentant les rôles et les niveaux de privilèges.
    
- **Imposer une authentification rigoureuse :** Déployer une politique de mots de passe robustes, uniques et renouvelés régulièrement, combinée à l'**authentification multifacteur (MFA / 2FA)** et à des algorithmes/protocoles éprouvés.
    
- **Vérifier les antécédents et encadrer les tiers :** Mener des vérifications d'antécédents professionnels et personnels (dans le cadre légal) pour les postes sensibles, et évaluer/surveiller régulièrement le niveau de sécurité des fournisseurs, sous-traitants et partenaires.
    
- **Former et sensibiliser en continu :** Organiser des formations régulières à la cybersécurité et à la protection des données pour les salariés et partenaires (une obligation légale au titre du **RGPD**).
### 1.3. Sécurité réseau, système et applicative

- **Filtrer les flux et réduire la surface d'attaque :** Configurer et maintenir des pare-feux (_firewalls_) pour contrôler le trafic entrant et sortant, segmenter le réseau local (VLAN), isoler les équipements compromis et désactiver les ports ou services réseau inutiles.
    
- **Encadrer les supports amovibles :** Interdire les clés USB non autorisées ou imposer une vérification systématique sur un poste isolé (_sas_ d'analyse) avant toute connexion au réseau de production.
    
- **Appliquer le « Never trust user input » et la traçabilité :** Valider et assainir systématiquement toutes les données en entrée des applications, et conserver une traçabilité fiable des accès et opérations (journaux d'événements/_logs_, _triggers_ d'audit).
    
- **Surveiller et tester proactivement :** Analyser régulièrement les _logs_, déployer des solutions de détection/prévention d'intrusion (**IDS / IPS**), réaliser des audits et tests d'intrusion (_pentests_) périodiques, et organiser des programmes de _bug bounty_ avec des chercheurs en sécurité éthique.
### 1.4. Anticipation, résilience et gouvernance

- **Établir des plans de continuité et de reprise :** Rédiger et mettre à jour un **Plan de Continuité d'Activité (PCA)** (maintien des fonctions vitales en mode dégradé) et un **Plan de Reprise d'Activité (PRA)** (procédures de remise en état des systèmes après sinistre), puis tester régulièrement ces scénarios.
    
- **Préparer la communication de crise :** Définir des protocoles de communication d'urgence clairs pour informer rapidement les équipes, partenaires, clients et autorités compétentes.
    
- **Piloter les risques et s'assurer :** Mettre à jour les analyses de risques et souscrire une assurance cyber adaptée en vérifiant attentivement les garanties, plafonds et exclusions.

### 1.5. Destruction sécurisée des données en entreprise

- **Documents papier :** Détruire les documents confidentiels via un destructeur de documents (déchiquetage aux normes de sécurité adaptées).
    
- **Supports numériques :** Les commandes de suppression classiques ou certains utilitaires ne garantissent pas l'effacement irréversible des données. **Chiffrer les données avant suppression** rend toute récupération inexploitable sans la clé ; pour les supports très sensibles ou en fin de vie, la **destruction physique** du support reste la méthode la plus sûre.
    

## 2. Bonnes pratiques communes (Entreprise et Personnel)

- **Appliquer la règle de sauvegarde 3-2-1 :** Maintenir au moins **3 copies** des données importantes, sur **2 supports différents**, dont au moins **1 copie hors site / en ligne sécurisée** (et idéalement isolée/immuable contre les _ransomwares_).
    
- **Tester les sauvegardes :** Vérifier périodiquement que les restaurations fonctionnent réellement et dans des délais acceptables.
    
- **Effacer durablement les fichiers sensibles :** Écraser les secteurs concernés par réécriture ou procéder à un effacement/formatage sécurisé adapté au support lorsqu'une suppression définitive est requise.

## 3. Bonnes pratiques au niveau personnel

### 3.1. Protection des appareils, logiciels et comptes

- **Maintenir les protections et mises à jour actives :** Garder le pare-feu, l'antivirus et l'anti-malware actifs et à jour, installer rapidement les correctifs de sécurité de l'OS, des navigateurs et des applications, et paramétrer les options de sécurité et de confidentialité.
    
- **Télécharger avec prudence et vérifier l'intégrité :** Ne télécharger des logiciels que depuis des sources officielles et fiables, et vérifier l'empreinte cryptographique (ex. : SHA-256) des exécutables lorsque disponible.
    
- **Sécuriser les appareils et connexions :** Verrouiller chaque appareil (ordinateur, smartphone, tablette) par un mot de passe robuste ou un code/biométrie, désactiver le Bluetooth lorsqu'il est inutile, et chiffrer les communications (notamment via un VPN sur les réseaux publics ou non chiffrés).
    
- **Chiffrer les données sensibles :** Protéger les disques durs, clés USB et échanges sensibles par chiffrement.
    
- **Gérer rigoureusement les mots de passe et comptes :** Utiliser des mots de passe longs, complexes et **uniques pour chaque service**, s'appuyer sur un gestionnaire de mots de passe, activer la **MFA/2FA** partout où elle est disponible, ne jamais partager ses mots de passe et éviter d'utiliser un compte administrateur pour l'usage quotidien.

### 3.2. Vigilance, lutte contre l'hameçonnage et réflexe _Zero Trust_

- **Se méfier des courriels, liens et pièces jointes :** Ne pas ouvrir de messages ou pièces jointes d'expéditeurs inconnus, et rester vigilant même face à un contact connu. Vérifier l'adresse réelle de l'expéditeur (ex. : un domaine officiel comme `dgfip.finances.gouv.fr` plutôt qu'une adresse générique suspecte), repérer les fautes d'orthographe ou fautes de frappe et les tentatives de _typosquatting_ (domaines imitant un site légitime), et scanner les pièces jointes avant ouverture.
    
- **Ne jamais divulguer d'informations sensibles à la demande :** Refuser de transmettre mots de passe, codes de validation ou données confidentielles par e-mail, SMS, messagerie instantanée ou téléphone.
    
- **Adopter l'état d'esprit** _**Zero Trust**_ **:** Ne jamais accorder une confiance implicite à une demande ou un appel — y compris lorsqu'il semble provenir d'un supérieur ou d'un proche (les voix pouvant être imitées par IA) — et toujours vérifier l'information via un second canal de communication indépendant.
    
- **Surveiller ses comptes et réagir vite :** Consulter régulièrement ses relevés bancaires et comptes en ligne pour signaler immédiatement toute opération suspecte ou demande de crédit non sollicitée, et réagir sans délai en cas de téléchargement automatique ou comportement anormal sur son appareil.

## 4. Bonnes pratiques pour les dispositifs physiques et équipements sensibles

- **Filtrer l'accès aux interfaces d'administration :** Restreindre l'accès aux interfaces de gestion des équipements réseaux, serveurs ou installations par **filtrage d'adresse IP source** (n'autoriser que les postes et applications d'administration légitimes).
    
- **Sécuriser l'accès distant aux installations (notamment industrielles) :** Passer obligatoirement par un **tunnel VPN** sécurisé afin de garantir une authentification robuste et l'intégrité des échanges.
    
- **Éliminer les identifiants par défaut et appliquer les correctifs :** Remplacer systématiquement tous les mots de passe et comptes par défaut dès la mise en service, et appliquer régulièrement les mises à jour de micrologiciels (_firmwares_) et correctifs de sécurité.
    
- **Isoler les équipements critiques :** Pour les matériels ultra-sensibles, privilégier la déconnexion d'Internet (_air-gap_ / réseau isolé) et effectuer l'administration uniquement sur place.