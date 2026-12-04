# 1. Failles liées à la gestion des identités et à l'authentification

La gestion des identités et des accès constitue un élément essentiel de la sécurité du système d'information. Une mauvaise gestion des comptes et des privilèges peut permettre à un attaquant d'accéder à des ressources sensibles ou d'étendre ses droits au sein du réseau.

- Attribution de privilèges excessifs aux utilisateurs, sans justification liée à leurs fonctions (non-respect du principe du moindre privilège).
- Absence d'authentification multifacteur (MFA), notamment pour les comptes administrateurs et les accès distants.
- Politique de mots de passe insuffisante : mots de passe faibles, réutilisés ou compromis.
- Utilisation de comptes partagés entre plusieurs salariés, empêchant une traçabilité fiable des actions.
- Maintien de comptes actifs après le départ d'un salarié ou la fin d'un contrat avec un prestataire.
- Absence de revue périodique des droits d'accès.
- Comptes administrateurs utilisés pour les activités quotidiennes.
- Absence de gestion spécifique des comptes à privilèges (PAM).
- Accès permanents accordés aux prestataires sans validation au cas par cas ni limitation dans le temps.
- Absence de contrôle des sessions et des connexions inhabituelles.
- Absence de procédure sécurisée de création, modification et suppression des comptes.

# 2. Failles liées à la sécurité du réseau et des infrastructures

Une mauvaise configuration du réseau et des infrastructures peut faciliter les intrusions, la propagation des logiciels malveillants et l'accès non autorisé aux ressources internes.

- Cloisonnement insuffisant du réseau (absence de segmentation ou de microsegmentation).
- Systèmes d'exploitation et équipements réseau obsolètes ou non maintenus.
- Maintien de services, ports et protocoles inutiles ou insuffisamment sécurisés.
- Exposition directe de services internes sur Internet sans protection adaptée.
- Mauvaise configuration des pare-feu et des règles de filtrage réseau.
- Absence de détection des activités réseau inhabituelles.
- Absence de systèmes de détection et de prévention des intrusions (IDS/IPS).
- Absence de surveillance des communications avec des infrastructures malveillantes, notamment les serveurs de commande et de contrôle (C2) utilisés par les botnets.
- Absence de protection adaptée contre les attaques par déni de service (DDoS).
- Utilisation de protocoles de communication non sécurisés ou obsolètes.
- Mauvaise sécurisation des accès Wi-Fi.
- Absence de sécurisation des accès distants et des VPN.
- Absence de cartographie actualisée du réseau et des équipements connectés.
- Mauvaise gestion des équipements personnels connectés au réseau de l'organisation (BYOD).
# 3. Failles liées à la sécurité des postes de travail et des terminaux

Les postes de travail constituent fréquemment un point d'entrée pour les cyberattaques. Ils peuvent être compromis à la suite de l'ouverture d'une pièce jointe malveillante, de l'exploitation d'une vulnérabilité ou du vol d'identifiants.

- Absence de solution de protection des terminaux (antivirus, EDR ou XDR).
- Absence de mises à jour régulières des systèmes et des logiciels.
- Utilisation de comptes administrateurs locaux par les utilisateurs.
- Absence de chiffrement des disques durs.
- Autorisation de l'installation de logiciels non contrôlés.
- Absence de contrôle des périphériques amovibles (clés USB, disques externes).
- Absence de verrouillage automatique des sessions.
- Mauvaise configuration des paramètres de sécurité des postes.
- Absence de gestion centralisée des terminaux.
- Utilisation de matériels personnels insuffisamment sécurisés pour accéder aux ressources professionnelles.
# 4. Failles liées à la protection des données et à la vie privée

Une mauvaise gestion des données personnelles et des informations sensibles peut entraîner des fuites, des accès non autorisés ou des traitements non conformes à la réglementation.

- Absence de cartographie des données personnelles et des traitements.
- Absence d'analyse d'impact relative à la protection des données (AIPD) lorsque celle-ci est obligatoire.
- Absence de classification des données selon leur niveau de sensibilité.
- Collecte excessive de données personnelles au regard des finalités poursuivies.
- Conservation des données au-delà des durées nécessaires.
- Absence de chiffrement des données sensibles, notamment lors de leur stockage ou de leur transmission.
- Contrôles insuffisants sur les accès aux données personnelles.
- Absence de traçabilité des consultations et des modifications de données sensibles.
- Mauvaise gestion des habilitations permettant à des collaborateurs d'accéder à des données sans nécessité professionnelle.
- Absence de procédures de suppression sécurisée des données.
- Transfert de données personnelles vers des prestataires sans vérification suffisante des garanties de sécurité.
- Absence de procédure de gestion des violations de données personnelles.
- Mauvaise gestion des demandes d'exercice des droits des personnes concernées.
## 5. Failles liées à la chaîne d'approvisionnement et aux prestataires

La sécurité d'une organisation dépend également de celle de ses fournisseurs, sous-traitants et partenaires. Une compromission chez un prestataire peut constituer un point d'entrée vers le système d'information de l'organisation cliente.

- Absence d'analyse des risques liés aux fournisseurs et aux sous-traitants.
- Absence d'évaluation préalable du niveau de sécurité des prestataires.
- Absence de clauses contractuelles relatives à la cybersécurité.
- Absence de contrôle des accès accordés aux partenaires externes.
- Maintien d'accès permanents pour des prestataires sans justification.
- Absence de vérification des mesures de sécurité mises en œuvre par les fournisseurs.
- Absence de suivi des vulnérabilités affectant les composants logiciels et matériels utilisés.
- Absence de correction des vulnérabilités critiques dans des délais adaptés.
- Utilisation de composants logiciels obsolètes ou présentant des vulnérabilités connues.
- Absence de surveillance des dépendances logicielles et des composants open source.
- Dépendance excessive à un fournisseur unique sans solution de continuité.
- Absence de procédure de révocation des accès et de restitution des données à la fin d'une prestation.
## 6. Failles liées au développement informatique et à la sécurité applicative

Les applications développées ou utilisées par une organisation peuvent présenter des vulnérabilités permettant à un attaquant de contourner les mécanismes de sécurité ou d'accéder à des données sensibles.

- Absence de protection suffisante des identifiants et secrets applicatifs (clés API, jetons d'accès, mots de passe).
- Stockage des mots de passe en clair ou avec des mécanismes de hachage insuffisants.
- Absence de validation et de contrôle des données fournies par les utilisateurs.
- Vulnérabilités liées aux injections SQL.
- Vulnérabilités de type Cross-Site Scripting (XSS).
- Mauvaise gestion des sessions et des jetons d'authentification.
- Contrôles insuffisants des droits d'accès aux ressources applicatives.
- Absence de tests de sécurité avant la mise en production.
- Absence d'analyse statique et dynamique du code (SAST/DAST).
- Mauvaise gestion des erreurs pouvant révéler des informations techniques sensibles.
- Utilisation de bibliothèques et de composants logiciels vulnérables.
- Absence de séparation entre les environnements de développement, de test et de production.
- Exposition involontaire de données sensibles dans les journaux applicatifs.
- Absence de procédure de correction des vulnérabilités découvertes.

# 7. Failles liées à la messagerie électronique et aux communications

La messagerie électronique demeure un vecteur privilégié des cyberattaques, notamment pour le phishing, l'usurpation d'identité et la diffusion de logiciels malveillants.

- Absence ou mauvaise configuration de SPF (Sender Policy Framework).
- Absence ou mauvaise configuration de DKIM (DomainKeys Identified Mail).
- Absence de politique DMARC (Domain-based Message Authentication, Reporting and Conformance), ou politique insuffisamment restrictive.
- Absence de filtrage efficace des courriels malveillants et des pièces jointes dangereuses.
- Protection insuffisante contre les tentatives d'usurpation d'identité (spoofing).
- Absence de détection des liens frauduleux et des domaines malveillants.
- Absence de mécanismes de protection contre les attaques par phishing et spear phishing.
- Mauvaise configuration des règles de transfert automatique des courriels.
- Absence de chiffrement adapté des communications contenant des informations sensibles.
- Absence de sensibilisation des utilisateurs aux risques liés aux courriels frauduleux.
- Absence de procédure de signalement des messages suspects.

# 8. Failles liées aux sauvegardes et à la continuité d'activité

Les sauvegardes constituent une protection essentielle contre la perte de données, les défaillances matérielles et les attaques par ransomware.

- Absence de sauvegardes régulières.
- Absence de stratégie de sauvegarde adaptée à la criticité des données.
- Sauvegardes accessibles directement depuis le réseau de production.
- Absence de sauvegardes hors ligne ou immuables.
- Absence de chiffrement des sauvegardes.
- Absence de contrôle régulier de l'intégrité des sauvegardes.
- Absence de tests de restauration.
- Absence de plan de continuité d'activité (PCA).
- Absence de plan de reprise d'activité (PRA).
- Absence de définition des objectifs de reprise (RTO et RPO).
- Absence de procédure documentée en cas de destruction ou de chiffrement des données.
## 9. Failles liées à la supervision et à la détection des incidents

Une organisation peut disposer de mécanismes de protection sans être capable de détecter rapidement une compromission de son système d'information.

- Absence de centralisation des journaux d'événements (logs).
- Absence de solution de supervision de sécurité de type SIEM.
- Absence de surveillance des comportements anormaux des utilisateurs et des systèmes.
- Absence d'alertes en cas de connexions inhabituelles ou de tentatives répétées d'authentification.
- Conservation insuffisante des journaux de sécurité.
- Absence de surveillance des comptes à privilèges.
- Absence de procédure de qualification et de traitement des alertes.
- Absence de plan de réponse aux incidents de sécurité.
- Absence de procédure d'escalade et de notification des incidents.
- Absence d'exercices de simulation de cyberattaques.
# 10. Failles liées à la sécurité physique

La sécurité informatique ne se limite pas aux systèmes numériques. L'accès physique aux équipements peut permettre de compromettre le système d'information.

- Accès insuffisamment contrôlé aux locaux techniques et aux salles serveurs.
- Absence de contrôle des visiteurs.
- Absence de protection des équipements informatiques contre le vol.
- Absence de sécurisation des baies informatiques et des infrastructures réseau.
- Absence de protection contre les risques environnementaux (incendie, inondation, surchauffe).
- Accès physique non révoqué après le départ d'un salarié ou d'un prestataire.
- Absence de procédure de destruction sécurisée des supports de stockage.
## 11. Failles liées au facteur humain et à l'organisation

Les comportements humains et les insuffisances organisationnelles peuvent fragiliser les dispositifs techniques de sécurité.

- Absence de sensibilisation régulière des salariés aux risques cyber.
- Méconnaissance des techniques de phishing, d'ingénierie sociale et d'usurpation d'identité.
- Absence de formation spécifique des administrateurs et des utilisateurs disposant de privilèges élevés.
- Absence de politique de sécurité des systèmes d'information (PSSI).
- Absence de procédures formalisées en matière de cybersécurité.
- Absence de responsable clairement identifié pour la sécurité du système d'information.
- Absence de contrôle du respect des règles de sécurité.
- Utilisation de services numériques non autorisés par l'organisation (Shadow IT).
- Transmission d'informations sensibles par des canaux non sécurisés.
- Absence de procédure de signalement des incidents ou comportements suspects.
# 12. Failles liées à l'intégration et à l'utilisation des outils d'intelligence artificielle

L'intégration de solutions d'intelligence artificielle dans les organisations introduit de nouveaux risques, notamment en matière de confidentialité, de contrôle des accès et de maîtrise des données.

- Absence de contrôle sur les données auxquelles les outils d'IA peuvent accéder.
- Absence de contrôle sur les droits d'accès accordés aux agents et assistants d'IA.
- Utilisation de données personnelles ou confidentielles dans des outils d'IA sans vérification préalable des conditions de traitement.
- Absence de politique encadrant l'utilisation des outils d'IA générative.
- Absence de contrôle sur les données transmises aux fournisseurs de solutions d'IA.
- Risque de divulgation d'informations sensibles dans les prompts.
- Absence de mécanismes de protection contre les attaques par injection de prompt (prompt injection).
- Absence de contrôle des actions réalisées par les agents autonomes.
- Attribution de privilèges excessifs aux agents d'IA connectés aux applications et aux systèmes d'information.
- Absence de validation humaine des actions sensibles réalisées par les outils d'IA.
- Absence de traçabilité des interactions et des actions réalisées par les systèmes d'IA.
- Absence de contrôle des données utilisées pour alimenter ou entraîner les modèles.
- Absence d'évaluation des risques liés aux extensions, connecteurs et plugins intégrés aux outils d'IA.
# 13. Synthèse : les principales conséquences d'une sécurité insuffisante

Les vulnérabilités précédemment recensées peuvent entraîner différentes conséquences pour une organisation.

| Conséquence                            | Exemples                                                             |
| -------------------------------------- | -------------------------------------------------------------------- |
| Atteinte à la confidentialité          | Vol d'identifiants, fuite de données personnelles, espionnage        |
| Atteinte à l'intégrité                 | Modification frauduleuse de données, altération de fichiers          |
| Atteinte à la disponibilité            | Ransomware, déni de service, destruction de données                  |
| Usurpation d'identité                  | Compromission de comptes, fraude au président, phishing              |
| Compromission du système d'information | Intrusion, élévation de privilèges, déplacement latéral              |
| Conséquences réglementaires            | Sanctions, mise en demeure, obligations de notification              |
| Conséquences financières               | Frais de remédiation, interruption d'activité, pertes d'exploitation |
| Atteinte à la réputation               | Perte de confiance des clients, partenaires et utilisateurs          |

# 14. Remarque sur l'utilisation de ce référentiel

La présence d'une vulnérabilité dans cette liste ne signifie pas nécessairement qu'une organisation est compromise ou qu'elle présente une non-conformité réglementaire.

L'évaluation doit tenir compte :

- De la probabilité d'exploitation de la vulnérabilité.
- De la facilité avec laquelle un attaquant pourrait l'exploiter.
- De la criticité des systèmes et des données concernés.
- Des mesures de sécurité compensatoires existantes.
- De l'impact potentiel sur l'activité de l'organisation.
    
Il convient donc de distinguer les vulnérabilités techniques, les insuffisances organisationnelles, les défauts de configuration et les risques réglementaires.