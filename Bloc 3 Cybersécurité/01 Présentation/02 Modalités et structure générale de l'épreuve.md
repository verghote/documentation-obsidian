
# Présentation 

- **Format et durée** : Épreuve écrite d'une durée de **4 heures**, affectée d'un **coefficient 4**.
- **Matériel** : Aucun document ni matériel n'est autorisé durant l'épreuve.
- **Dossier sujet** : Le sujet comporte une présentation du contexte d'entreprise (ESN, PME, association ou grand compte) accompagnée d'un **dossier documentaire de 10 à 13 pages** (schémas relationnels, extraits de code, logs, politiques de sécurité, documentation technique).
- **Barème** : L'épreuve est notée sur **80 points**, répartis en général sur 3 à 4 dossiers thématiques indépendants.
- **Évaluation** : Les grilles de correction officielles évaluent chaque question selon quatre niveaux de maîtrise (**Excellente maîtrise**, **Bonne maîtrise**, **Maîtrise partielle**, **Non maîtrisé**).

# Les 4 grands axes de compétences évalués

## Analyse des risques, gouvernance et PSSI

- **Évaluation des besoins de sécurité (DICP)** : Vous devez évaluer ou justifier les besoins de sécurité sur des cas d'utilisation (_user stories_) selon les quatre critères fondamentaux :
    - **Disponibilité (D)** : Garantir l'accès au service au moment voulu.
    - **Intégrité (I)** : Assurer l'exactitude et l'exhaustivité des données.
    - **Confidentialité (C)** : Prévenir la divulgation non autorisée des données.
    - **Preuve / Traçabilité (P)** : Conserver des traces opposables en cas de litige ou de contestation.
- **Événements redoutés et impacts métier** : Caractériser l'impact métier (perte financière, atteinte à l'image, arrêt de production, concurrence déloyale) et le niveau de gravité d'un scénario de risque (ex. rançongiciel, vol de mots de passe, requêtes abusives).
- **Méthodes d'analyse de risques** : Exploiter ou alimenter des matrices d'analyse de risques (ex. méthode EBIOS, _abuser stories_).
- **Sensibilisation et hygiène informatique** : Proposer des mesures de sensibilisation des employés (ateliers, charte informatique, rappels sur les mots de passe et le verrouillage de session, campagnes de faux hameçonnage).

## Protection des données à caractère personnel (DCP) et conformité RGPD

- **Identification des données** : Distinguer les **données à caractère personnel (DCP)** simples (nom, courriel, adresse IP, immatriculation) des **données sensibles** (données de santé, biométrie, mobilité réduite, convictions).
- **Exercice des droits et registre des traitements** :
    - Décrire les modalités de réponse aux droits des personnes (accès, rectification, effacement) dans le **délai légal de 1 mois**.
    - Consigner et décrire les traitements traitant des DCP dans le **registre des traitements**.
- **Gestion des violations de données** : Identifier les obligations réglementaires en cas de fuite ou de violation de données (notification à la **CNIL dans les 72 heures**, information des personnes si risque élevé, inscription au registre des violations).
- **Techniques de protection des DCP** :
    - **Chiffrement** des données sensibles en base de données (ex. fonctions SQL `AES_ENCRYPT` / `AES_DECRYPT`, chiffrement par clé symétrique).
    - **Anonymisation et pseudonymisation** des données destinées aux affichages publics ou aux environnements de test.
    - Respect des règles de gestion des **cookies** (consentement libre, possibilité de refuser aussi facilement que d'accepter).

## Sécurisation des applications applicatives (Web, API & Mobile)

- **Protection contre le Top 10 OWASP** :
    - **Injections SQL** : Neutralisation systématique via l'utilisation de requêtes préparées avec paramètres liés (`prepare`, `bindParam`, `bindValue`).
    - **Cross-Site Scripting (XSS)** : Nettoyage/échappement des données saisies et affichées selon le contexte (fonctions d'échappement HTML/JS comme `esc()`, `htmlspecialchars`, désinfection de formulaires).
    - **Cross-Site Request Forgery (CSRF)** : Mise en place de jetons synchroniseurs de session (_Synchronizer tokens_) transmis dans des champs masqués.
    - **Contrôles d'accès défaillants (IDOR / Privilèges)** : Vérification systématique du droit d'accès et de l'appartenance de la ressource à l'utilisateur connecté.
- **Gestion de l'authentification et des jetons** :
    - Stockage sécurisé des mots de passe par **hachage avec salage** (Bcrypt, Argon2i) pour rendre inefficaces les attaques par _rainbow table_.
    - Mise en œuvre de l'**authentification à deux facteurs (2FA / OTP)** et du **Single Sign-On (SSO)** via jetons de sécurité (**JWT**, OpenID Connect, gestion de la durée de validité et rafraîchissement).
    - Validation de la **complexité des mots de passe** (longueur minimale, majuscules, minuscules, chiffres, caractères spéciaux) et historisation des anciens mots de passe pour empêcher la réutilisation.
- **Sécurisation des API REST** :
    - Utilisation obligatoire du protocole **HTTPS** pour chiffrer le canal de communication et contrer les attaques de type _Man-in-the-Middle_ (MitM) ou de rejeu de jetons.
    - Limitation du nombre de requêtes (_Rate limiting_ / IPS) pour prévenir les attaques par déni de service (DoS) et de force brute.
    - Sécurisation des méthodes HTTP sensibles (`PUT`, `DELETE`) par vérification des contrôles de droits.

## Sécurisation des bases de données, journalisation et gestion des incidents

- **Sécurité des bases de données** :
    - Application du **principe du moindre privilège** sur les comptes du SGBD (`GRANT`, `REVOKE`, restriction par hôte/IP).
    - Développement de **déclencheurs (****triggers****)** SQL pour appliquer des contraintes de sécurité complexes, valider des règles métier ou historiser les modifications d'habilitations.
    - Utilisation de **transactions** pour maintenir l'intégrité de la base de données en cas d'opérations multiples indissociables.
- **Journalisation (Logs) et preuves numériques** :
    - Conception et analyse de la journalisation des accès et des actions sensibles (traçabilité de l'adresse IP, identifiant, horodatage, action et ressource concernée).
    - Conservation réglementaire des journaux (entre **6 mois et 1 an** selon la CNIL) et distinction entre archivage chiffré et sauvegarde.
    - Analyse de fichiers de logs (`auth.log`, logs Web, logs SGBD) pour détecter les anomalies et identifier la nature de l'attaque (force brute, injection, exfiltration).
    - Procédures d'isolation et d'intégrité des preuves (débranchement réseau, conservation de copies physiques/disques, conservation des chaînes de log).

# Éventail des travaux demandés aux candidats

Les épreuves E7 combinent toujours de la **réflexion méthodologique** et de la **mise en pratique technique** :

1. **Rédaction et justifications théoriques** : Expliquer une faille de sécurité, justifier des choix techniques (ex. pourquoi un hachage plutôt qu'un chiffrement, pourquoi un trigger plutôt qu'un contrôle applicatif), expliciter une obligation juridique ou rédiger des notes/courriels professionnels.
2. **Développement applicatif (Java, PHP, C#)** : Compléter ou modifier des méthodes de contrôleur, de DAO ou de modèles pour ajouter du filtrage, valider des données, gérer des sessions ou implémenter des tests unitaires (JUnit, PHPUnit).
3. **Programmation SQL et administration SGBD** : Écrire des requêtes d'extraction/modification, des vues SQL, des procédures stockées, des déclencheurs (_triggers_) complexes et des commandes de gestion de privilèges (`GRANT` / `REVOKE`).
4. **Modélisation de données (MCD / UML)** : Faire évoluer des schémas relationnels, diagrammes de classes ou schémas entité-association pour prendre en compte de nouvelles contraintes d'habilitation, de traçabilité ou de respect de la vie privée