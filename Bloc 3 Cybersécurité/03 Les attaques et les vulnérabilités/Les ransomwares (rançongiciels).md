# 1. Qu'est-ce qu'un ransomware ?

Un **ransomware** (ou rançongiciel) est un logiciel malveillant qui restreint l'accès aux données ou au système d'exploitation d'une victime — le plus souvent en **chiffrant** les fichiers (on parle de *crypto-ransomware*) ou en verrouillant l'accès au système (*locker*) — puis exige le paiement d'une rançon, généralement en cryptomonnaie, en échange d'une clé ou d'un outil de déchiffrement.

Dans la majorité des attaques modernes, les attaquants ne se limitent plus au chiffrement :
* **Double extorsion :** l'attaquant vole (exfiltre) des données sensibles avant de chiffrer les systèmes, puis menace de les publier ou de les vendre si la rançon n'est pas payée.
* **Extorsion sans chiffrement (*data-only extortion*) :** l'attaquant exfiltre les données et réclame une rançon sous menace de fuite, sans forcément chiffrer les postes ou serveurs.
* **Modèle RaaS (*Ransomware-as-a-Service*) :** des groupes criminels louent ou partagent leurs outils et infrastructures à des affiliés qui réalisent l'intrusion, moyennant un pourcentage sur les rançons.

# 2. Les mesures pour limiter les risques

## Sauvegardes et résilience

* **Sauvegardes régulières, testées et isolées :** appliquer une logique de sauvegarde hors ligne ou immuable (non modifiable et non supprimable par un compte compromis) et tester régulièrement la restauration.
* **Redondance et continuité d'activité :** prévoir des systèmes redondants et un Plan de Reprise d'Activité (PRA) / Plan de Continuité d'Activité (PCA) éprouvé.

## Contrôle d'accès, identités et chiffrement

* **Moindre privilège :** limiter les droits de chaque compte utilisateur et service au strict nécessaire ; éviter d'utiliser un compte administrateur au quotidien ou pour la navigation web.
* **Authentification forte (MFA) :** généraliser la double authentification (de préférence résistante au phishing) sur tous les accès sensibles, VPN, messageries et comptes d'administration.
* **Mots de passe :** exiger des mots de passe longs, uniques et gérés via un gestionnaire sécurisé (privilégier la robustesse et la détection de compromission plutôt qu'une rotation systématique fréquente sans signal d'alerte).
* **Chiffrement des données :** chiffrer les données sensibles (données personnelles au sens du RGPD, données métiers, secrets) au repos et en transit.

## Architecture, mises à jour et surveillance

* **Mises à jour de sécurité :** appliquer rapidement les correctifs sur les systèmes d'exploitation, logiciels, hyperviseurs et équipements exposés (VPN, pare-feux, messageries).
* **Segmentation réseau :** cloisonner le réseau (VLANs, pare-feux internes, segmentation des sauvegardes et de l'Active Directory) afin de freiner la propagation latérale.
* **Protection des terminaux et supervision :** maintenir un EDR / antivirus à jour, activer la journalisation et superviser les événements via un SIEM ou un SOC (alertes sur chiffrement massif de fichiers, exfiltration anormale, connexions hors horaires ou élévation de privilèges).

## Sensibilisation et hygiène numérique

* **Sensibilisation régulière :** organiser des formations et simulations de phishing pour repérer les messages frauduleux, éviter les pièces jointes ou liens suspects et signaler immédiatement tout comportement anormal.
* **Navigation prudente :** éviter les sites peu fiables et les téléchargements provenant de sources non vérifiées.

# 3. Que faire en cas d'attaque par ransomware ?

1. **Isoler immédiatement les systèmes infectés :** déconnecter les machines compromises du réseau (filaire, Wi-Fi, VPN) et couper les accès réseau/partages à risque pour stopper la propagation, tout en évitant d'éteindre brutalement une machine si une analyse forensique mémoire est prévue.
2. **Alerter et mobiliser les équipes :** prévenir immédiatement la direction, l'équipe informatique/cybersécurité et, si besoin, un prestataire spécialisé en réponse à incident.
3. **Évaluer l'ampleur de l'attaque :** identifier les systèmes touchés, les comptes compromis, les notes de rançon, les extensions de fichiers modifiées et la nature des données potentiellement exfiltrées.
4. **Ne pas payer la rançon :** le paiement ne garantit ni le déchiffrement complet ni la non-diffusion des données volées, finance l'écosystème criminel et peut poser des difficultés juridiques ou assurantielles.
5. **Conserver les preuves et documenter :** garder les journaux, fichiers suspects et chronologie des actions dans un registre dédié (notamment pour le registre des violations de données).
6. **Reconstruire et restaurer proprement :** assainir l'environnement, corriger la faille initiale, réinstaller/restaurer les systèmes à partir de sauvegardes saines et vérifier l'absence de persistance avant la remise en production.
7. **Déclarer et notifier selon les obligations :**
   * **RGPD / CNIL :** notifier la violation à la CNIL dans les **72 heures** dès lors qu'elle présente un risque pour les droits et libertés des personnes concernées (ou en cas de doute), et informer les personnes concernées si le risque est élevé.
   * **Autorités et plainte :** porter plainte auprès des services compétents (police/gendarmerie) et déclarer l'incident aux dispositifs nationaux pertinents (ex. CERT-FR / ANSSI pour les entités concernées, ou Cybermalveillance.gouv.fr).

# 4. Les impacts

* **Opérationnels :** interruption d'activité, indisponibilité des applications et des données indispensables au fonctionnement de l'organisation.
* **Données et réputation :** perte ou fuite de données sensibles/personnelles, dégradation de la confiance des clients, partenaires et usagers, et coûts de gestion de crise.
* **Juridiques et financiers :** pertes d'exploitation, frais de remédiation et sanctions administratives (notamment au titre du RGPD en cas de manquement aux obligations de sécurité, d'absence de notification sous 72 heures à la CNIL ou de défaut d'information des personnes concernées).

# 5. Exemples connus de ransomwares

* **WannaCry (2017) :** propagation massive exploitant une vulnérabilité du protocole SMB sous Windows.
* **NotPetya / Petya / ExPetr (2017) :** attaque destructrice à propagation rapide ayant causé des dommages mondiaux majeurs.
* **Locky :** diffusé massivement via des campagnes d'e-mails malveillants et pièces jointes.
* **Ryuk :** ransomware ciblant particulièrement les entreprises et organisations publiques avec des demandes de rançon élevées.
* **Sodinokibi / REvil :** acteur majeur de la double extorsion et du modèle RaaS.
* **LockBit** ainsi que d'autres familles telles que **RansomEXX** ou **Cheerscrypt** : exemples illustrant l'évolution continue des campagnes d'extorsion (et l'impact des opérations coordonnées des forces de l'ordre qui perturbent certains groupes sans faire disparaître totalement la menace).


# 6. Questions fréquentes

## À quelle date remonte la première attaque connue par ransomware ?
La première attaque connue remonte à **1989** avec le cheval de Troie **« AIDS Trojan »** (ou **« PC Cyborg »**), diffusé sur disquettes lors d'une conférence sur le sida. Il chiffrait certains fichiers ou masquait l'accès aux répertoires et demandait le paiement d'une rançon de 189 dollars à une adresse postale.

## À combien s'élève le marché du ransomware ?
Il représente **plusieurs milliards de dollars** à l'échelle mondiale chaque année (en cumulant les rançons versées, les coûts d'arrêt d'activité, de restauration et de réponse à incident).

## En quoi consiste la double extorsion ?
L'attaquant **exfiltre les données sensibles avant de chiffrer** les systèmes : si la victime refuse de payer, il menace de divulguer ou vendre ces données, exposant l'organisation à une perte de confiance, à des suites juridiques et à des sanctions (notamment au titre du RGPD).