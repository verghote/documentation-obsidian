Un **logiciel malveillant** (_malware_) est un programme ou code qui s'installe sur un système sans le consentement éclairé de l'utilisateur afin de porter atteinte à la **confidentialité**, à l'**intégrité** ou à la **disponibilité** des données et des services.

Pour analyser et classer une infection, on observe cinq critères principaux :

- **Forme interne :** code compilé ou assembleur, script (JavaScript, VBScript, PowerShell), macro, contrôle ActiveX, extension de navigateur ou charge utile intégrée dans un programme tiers.
    
- **Support (forme externe) :** fichier exécutable ou archive (`.exe`, `.scr`, `.bat`, `.js`, `.zip`), document bureautique avec macros, PDF exploitant une faille du lecteur, e-mail HTML, page web compromise (même sur un site légitime piraté) ou installateur gratuit piégé.
    
- **Activation :** exécution d'un programme, ouverture d'une pièce jointe ou d'un document, visite d'une page piégée, installation d'un logiciel « conteneur » ou connexion d'un support amovible (ex. `autorun.inf`).
    
- **Propagation :** auto-réplication via le réseau ou le carnet d'adresses, infection d'autres fichiers, ou absence de propagation autonome (ex. cheval de Troie ou spyware nécessitant une action ou un vecteur externe).
    
- **Actions :** exfiltration de données (identifiants, mots de passe, inventaire système), ouverture d'une porte dérobée (_backdoor_), enrôlement dans un réseau de machines zombies (_botnet_) pour du déni de service, création de compte administrateur, altération du système ou du registre (blocage du mode sans échec ou de l'antivirus), détournement de navigation (modification du fichier `hosts` ou des paramètres DNS, _phishing_ / _pharming_) ou chiffrement des fichiers.

## 2. Principales familles de malwares

|**Famille**|**Forme et activation**|**Comportement principal**|**Mesures de prévention**|
|---|---|---|---|
|**Virus**|Code malveillant greffé à un fichier ou secteur de démarrage ; activé à l'exécution du programme hôte.|S'insère dans d'autres programmes pour se propager ; peut altérer ou supprimer des fichiers, dégrader les performances ou compromettre le système.|Antivirus à jour, prudence sur les exécutables et fichiers reçus, sauvegardes régulières.|
|**Ver**|Programme ou script autonome ; se propage souvent via le réseau ou la messagerie.|Se réplique et se diffuse d'une machine à l'autre sans dépendre d'un fichier hôte à infecter.|Ne pas ouvrir les pièces jointes douteuses, maintenir les systèmes patchés, filtrage réseau/messagerie.|
|**Cheval de Troie**|Programme d'apparence légitime ou utile (crack, keygen, faux codec, faux utilitaire, lien piégé).|Ne se réplique pas seul ; exécute des actions cachées (accès distant, vol de données, installation d'autres malwares).|Télécharger uniquement depuis des sources officielles, pare-feu, éviter les cracks et sites à risque.|
|**Spyware**|Logiciel espion souvent regroupé avec des freewares/sharewares ou faux utilitaires.|Collecte discrètement des informations (habitudes, identifiants, saisies clavier via _keylogger_) et modifie parfois des réglages.|Solutions anti-malwares/anti-spyware, vérification des installateurs, limiter les droits utilisateur.|
|**Adware**|Composant publicitaire intégré à un logiciel gratuit ou une extension de navigateur.|Affiche des publicités intrusives, modifie la page d'accueil ou le moteur de recherche, et suit parfois la navigation.|Lire les étapes d'installation (décocher les options annexes), nettoyer les extensions indésirables.|

_(À noter : la désinstallation du programme principal ne supprime pas toujours un adware ou un spyware déjà installé sur le système.)_

## 3. Autres menaces, techniques d'attaque et catégories connexes

Tous les éléments ci-dessous ne sont pas des malwares au sens strict, mais ils participent aux mêmes chaînes d'attaque ou relèvent des mêmes risques opérationnels :

- **Ransomware (rançongiciel) :** malware qui chiffre les fichiers de la victime et exige une rançon (souvent en crypto-monnaie) pour obtenir la clé de déchiffrement.
    
- **Rootkit :** ensemble de mécanismes visant à dissimuler la présence d'un malware ou d'un attaquant en modifiant des composants système ou des fonctions de bas niveau ; une réinstallation complète du système est souvent nécessaire pour garantir l'assainissement.
    
- **Keylogger :** outil (logiciel ou matériel) enregistrant les frappes au clavier pour dérober des mots de passe ou données sensibles.
    
- **Exploit :** code ou programme tirant parti d'une vulnérabilité logicielle non corrigée pour exécuter du code ou installer un malware.
    
- **Hijacker :** programme ou script modifiant les paramètres du navigateur (page d'accueil, recherche, barres d'outils, _Browser Helper Objects_) sans accord clair.
    
- **Rogue / Scareware :** faux logiciel de sécurité ou fausses alertes alarmistes imitant l'OS ou un antivirus pour pousser l'utilisateur à télécharger un malware ou à payer un faux outil.
    
- **Riskware :** programme légitime ou utilitaire (prise en main à distance, serveur FTP, outil d'administration) qui n'est pas malveillant en soi, mais peut être détourné par un attaquant.
    
- **Jokeware :** programme inoffensif sur le plan technique mais affichant de fausses alertes (faux formatage, faux virus) ; peut toutefois perturber les utilisateurs ou masquer de vraies alertes.
    
- **Phishing / Pharming :** le _phishing_ trompe l'utilisateur via de faux messages et faux sites imitant un service légitime ; le _pharming_ redirige vers un faux site en altérant la résolution de nom (fichier `hosts` local ou DNS).
    
- **Spam :** envoi massif d'e-mails non sollicités (souvent publicitaires ou piégés), qui encombre les messageries et peut s'appuyer sur des machines infectées servant de relais.
    
- **Hoax (canular) :** rumeur ou fausse alerte diffusée en chaîne (faux virus, fausse promotion, vieille alerte recyclée) pouvant saturer les échanges ou inciter à de mauvaises manipulations.
    

## 4. Synthèse des réflexes de défense

- **Prévention :** installer les mises à jour de sécurité (OS, navigateurs, logiciels), éviter les cracks et pièces jointes suspectes, utiliser un compte standard au quotidien et garder un pare-feu actif.
    
- **Détection et nettoyage :** maintenir un outil de sécurité à jour et effectuer des analyses ciblées ; en cas de compromission profonde (comme un _rootkit_ ou un _ransomware_), isoler la machine, restaurer des sauvegardes saines hors ligne et réinstaller proprement si nécessaire.