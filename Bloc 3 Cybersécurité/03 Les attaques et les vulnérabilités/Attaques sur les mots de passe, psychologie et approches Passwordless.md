Les identifiants restent l'une des cibles privilégiées des attaquants : selon les analyses sectorielles récentes (notamment le *Verizon DBIR* et les rapports sur les fuites de données), les identifiants compromis figurent parmi les principaux vecteurs d'accès initial et alimentent une part importante des attaques applicatives web. Comme le résument souvent les analystes de cybersécurité, les attaquants cherchent de plus en plus à **« se connecter plutôt que de pirater »** (*logging in, not hacking in*).

# 1. Panorama exhaustif des attaques visant les mots de passe

Pour obtenir un mot de passe ou exploiter un compte, un attaquant ne se limite pas au test exhaustif de combinaisons. On peut regrouper les techniques en quatre grandes familles :

## 1.1. Attaques automatisées et calculatoires

* **Attaque par force brute (*Brute Force*) :** Test systématique de toutes les combinaisons possibles d'un jeu de caractères jusqu'à trouver la bonne. Très efficace sur des mots de passe courts ou à faible entropie, mais coûteuse en temps dès que la longueur et la diversité augmentent.

* **Attaque par dictionnaire et règles (*Dictionary Attack* + *Rule-based*) :** Utilisation de listes de mots fréquents, de mots de passe déjà exposés dans des fuites et de règles de transformation automatisées : ajout de chiffres à la fin (`1`, `123`, `2026`), majuscule initiale, substitution de caractères (*leetspeak* : `a` $\to$ `@` ou `4`, `e` $\to$ `3`, `o` $\to$ `0`, `s` $\to$ `$`).

* **Attaque par pulvérisation de mots de passe (*Password Spraying*) :** Au lieu de tester des milliers de mots de passe sur **un** compte (ce qui déclenche des blocages après échecs répétés), l'attaquant teste **quelques mots de passe très courants** (ex. : `Welcome123!`, `Entreprise2026!`) sur **un grand nombre de comptes** en espaçant les tentatives pour éviter le verrouillage.

* **Bourrage d'identifiants (*Credential Stuffing*) :** Réutilisation automatisée de couples `identifiant / mot de passe` (ou `email / mot de passe`) issus d'une fuite de données sur d'autres services, en misant sur la réutilisation des mots de passe par les utilisateurs.

* **Attaques hors ligne (*Offline Cracking*) sur hashes :** Si l'attaquant obtient la base de données contenant les empreintes (*hashes*) des mots de passe, il peut tester des milliards d'hypothèses par seconde sur du matériel spécialisé (GPU) sans être ralenti par le serveur cible — d'autant plus vite si l'algorithme de hachage est rapide et non adapté (comme MD5 ou SHA-1/SHA-256 sans salage/facteur de coût adapté, contrairement à `Argon2id` ou `bcrypt`).

## 1.2. Attaques ciblées, collecte d'informations et logiciels malveillants

* **Attaque par brèche / *OSINT* / profilage personnel :** Construction d'un dictionnaire sur mesure à partir d'informations publiques ou glanées sur les réseaux sociaux : prénom, nom, date de naissance, nom du conjoint/enfant/animal, club sportif, ville, entreprise.

* **Logiciels espions et voleurs d'informations (*Keyloggers* et *Infostealers*) :**

  * Un *keylogger* enregistre les frappes clavier.

  * Un *infostealer* (malware très répandu) extrait directement les mots de passe enregistrés dans les navigateurs web, les jetons de session, les clés SSH/API et les données de formulaire, puis les exfiltre vers l'attaquant.

* **Attaques réseau et interception (*Man-in-the-Middle* / *AiTM* — *Adversary-in-the-Middle*) :** Interception ou relais d'une session d'authentification (notamment via des pages de connexion inversées ou des proxys) permettant de capter le mot de passe ou le jeton de session.

## 1.3. Attaques psychologiques et d'ingénierie sociale

Les mots de passe ne sont pas compromis uniquement par des calculs : la manipulation humaine reste un levier redoutable.

* **Hameçonnage (*Phishing*), *Spear Phishing* et *Smishing* :** Envoi de courriels, SMS ou messages imitant une banque, une administration, un collègue ou un service interne avec une fausse page de connexion conçue pour récupérer les identifiants (et parfois le code 2FA en temps réel).

* **Prétexting et faux support technique (*Helpdesk* / *Vishing*) :** L'attaquant se fait passer pour un technicien informatique, un collègue ou un responsable invoquant une urgence (blocage de compte, mise à jour obligatoire, audit, problème de paie) pour obtenir un mot de passe, une réinitialisation ou la validation d'une demande MFA.

* **Fatigue MFA (*MFA Fatigue* / *Prompt Bombing*) :** Envoi répété de notifications d'approbation sur le téléphone de la victime (parfois de nuit ou lors d'une réunion) jusqu'à ce qu'elle approuve par lassitude ou erreur pour faire cesser les alertes.

* **Exploitation de la confiance et de l'urgence cognitive :** Sous l'effet du stress, de la précipitation ou de l'autorité perçue, l'utilisateur court-circuite ses réflexes de vérification.

## 1.4. Faiblesses de gestion et de stockage

* **Mots de passe par défaut ou partagés :** Comptes d'administration (`admin`), équipements réseau/IoT ou comptes génériques d'équipe conservant un mot de passe d'usine ou connu de tous.

* **Stockage en clair ou dans des supports non sécurisés :** Mots de passe écrits sur un post-it, dans un fichier texte non chiffré, envoyés par e-mail/messagerie ou enregistrés dans un navigateur non verrouillé sur un poste partagé.


# 2. Chiffres récents : ce que révèlent les classements de mots de passe

Les études récentes sur les mots de passe exposés (notamment l'édition **NordPass 2026**, construite sur des données collectées entre septembre 2025 et septembre 2026 dans 44 pays, ainsi que les analyses sur les brèches et la réutilisation d'identifiants) montrent une constante inquiétante : **les habitudes évoluent beaucoup plus lentement que les capacités d'attaque**.

* **Toujours les mêmes séquences en tête :** `123456` reste le mot de passe le plus fréquent au classement mondial NordPass 2026 (avec plus de 7,2 millions d'occurrences recensées dans le jeu de données analysé), suivi de `admin` (plus de 4,4 millions), `12345678` et `123456789`. En France également, `123456`, `admin`, `password`, `123456789` et `12345678` (ainsi que des motifs clavier comme `azerty` ou `azertyuiop`) figurent parmi les plus courants.

* **Concentration massive :** Une très grande part des occurrences recensées se concentre sur les premières dizaines de mots de passe (plus de la moitié sur le top 10 dans le classement NordPass 2026, et environ deux tiers sur le top 20), et les suites purement numériques ou motifs clavier représentent une part importante du top 200.

* **La fausse sécurité de la « complexité classique » :** Ajouter un caractère spécial ou une majuscule de façon prévisible (comme `Pass@123`, `Admin@123`, `Password2026!`) figure désormais régulièrement dans les classements de mots de passe les plus fréquents : les outils d'attaque intègrent ces motifs standards depuis longtemps. À l'inverse, **la longueur** (par exemple une phrase de passe longue ou un mot de passe généré aléatoirement d'au moins 14 caractères) et **l'unicité** pèsent davantage que les règles artificielles courtes.

* **Rapidité de cassage :** Sur les mots de passe les plus courants ou courts, le craquage peut prendre **moins d'une seconde** dès lors que l'attaquant dispose d'une liste de mots de passe fréquents ou d'un *hash* faible.

* **Porosité perso / pro et réutilisation :** Une part notable des mots de passe les plus courants se retrouve aussi bien sur des comptes personnels que professionnels, et la réutilisation d'un même mot de passe sur plusieurs services reste fréquente (dans les analyses sur les infections *infostealer* / télémétrie récente, moins de la moitié des mots de passe d'un utilisateur moyen sont parfois uniques d'un compte à l'autre, ce qui rend le *credential stuffing* particulièrement rentable).

# 3. Mauvaise hygiène utilisateur et raisons de l'absence de mot de passe unique par application

Pourquoi tant d'utilisateurs — y compris avertis — réutilisent-ils le même mot de passe ou choisissent-ils des mots de passe faibles ? Ce n'est pas uniquement de la négligence : c'est souvent le résultat de **contraintes cognitives, ergonomiques et organisationnelles**.

## 3.1. Les principales causes de non-unicité des mots de passe

1. **Surcharge cognitive et limite de mémoire humaine :** L'utilisateur moyen possède des dizaines, voire des centaines de comptes en ligne. Mémoriser autant de secrets complexes et différents est psychologiquement coûteux.

2. **Absence d'outil adapté (gestionnaire de mots de passe) :** Sans gestionnaire de mots de passe, créer un mot de passe unique pour chaque site oblige à le noter quelque part ou à le deviner à chaque connexion — ce qui pousse au recyclage (souvent avec une légère variation comme `MotDePasse!Amazon` ou `MotDePasse!2026`).

3. **Règles de mots de passe contradictoires et frustrantes :** Certains sites imposent un minimum de 8 caractères, d'autres un maximum de 12 ou 16, d'autres interdisent certains caractères spéciaux ou forcent un changement régulier. Face à ces incompatibilités, l'utilisateur finit par réutiliser une formule unique qu'il pense maîtriser.

4. **Friction à l'inscription et à la connexion :** Lorsqu'on crée un compte rapidement pour un achat ponctuel, un article ou un service secondaire, on investit peu d'effort cognitif et on réutilise un mot de passe déjà connu.

5. **Culture du « ça ne m'arrivera pas » et manque de perception immédiate du risque :** Tant qu'un compte n'a pas été piraté, le bénéfice d'un mot de passe unique semble abstrait face à l'effort immédiat qu'il demande.

6. **Absence de politique ou d'outillage en entreprise :** Quand l'organisation n'impose pas de SSO (*Single Sign-On*), de gestionnaire de mots de passe ou d'authentification résistante au phishing, les salariés reproduisent leurs habitudes personnelles sur les outils professionnels.

## 3.2. Les mauvaises habitudes les plus fréquentes

* Réutiliser le même mot de passe sur sa boîte mail, ses réseaux sociaux, ses sites marchands et son compte professionnel (un seul site compromis expose alors tous les autres).

* Choisir des mots de passe courts, prévisibles ou liés à son identité (`prénom + année`, `123456`, `azerty`).

* Enregistrer ses mots de passe dans un fichier non chiffré ou les partager par message/mail ou encore pire les noter dans un carnet et se faire dériber le carnet.

* Cliquer sur des liens de connexion sans vérifier l'URL ou valider des notifications MFA sans réfléchir.

* Ignorer les alertes de connexion suspecte ou de fuite de données.

Remarque sur la responsabilté en cas d'usurpation d'identité ayant améné une fuite de données par exemple ou même la mise en place d'un ransomware : 

Sanctions disciplinaires possibles si  indiqué clairment dans la charte informatique ou le contrat de travail signé par le salarié, atténuées en cas de réactivité immédiate

Même si l'origine passe par un mot de passe noté dans un carnet disparu, l'entreprise reste tenue à ses propres obligations de sécurité (gestion des droits, authentification forte : 2FA, sauvegardes, détection, etc.).

# 4. Mesures alternatives : l'authentification sans mot de passe (*Passwordless*)

Parce que les mots de passe sont à la fois difficiles à retenir de manière unique, vulnérables au *phishing* et exposés aux fuites de bases de données, l'authentification **sans mot de passe** (*passwordless*) vise à **supprimer le secret partagé textuel** (le mot de passe envoyé ou vérifié à chaque connexion).

## 4.1. Les grandes approches *Passwordless*

1. **Les *Passkeys* (standards FIDO2 / WebAuthn) — La référence moderne :**
   * Reposent sur la **cryptographie asymétrique** (une paire de clés : publique et privée).

   * Lors de l'inscription, l'appareil de l'utilisateur (ordinateur, smartphone, clé de sécurité matérielle) génère une clé privée **stockée dans un module sécurisé** (TPM, Secure Enclave, *passkey* synchronisée via un gestionnaire/trousseau) et envoie uniquement la clé publique au serveur.

   * Lors de la connexion, le serveur envoie un défi (*challenge*) unique ; l'appareil signe ce défi localement après déverrouillage (biométrie, code PIN ou geste sur clé physique). **La clé privée ne quitte jamais l'appareil** et aucun mot de passe n'est transmis ni stocké côté serveur.

   * **Résistance au *phishing* :** Le protocole WebAuthn lie cryptographiquement la signature au **nom de domaine exact** (`rpId` / origine). Même si la victime clique sur un faux site imitant `banque.fr`, le navigateur ne signera pas le défi pour le faux domaine : l'attaque par *phishing* classique et beaucoup d'attaques *Adversary-in-the-Middle* sont ainsi bloquées.

2. **Clés de sécurité matérielles (FIDO2 / U2F, ex. : clés USB / NFC) :**
   * Dispositifs physiques dédiés particulièrement adaptés aux postes sensibles, administrateurs et environnements industriels/professionnels. Ils offrent une forte sécurité matérielle et ne dépendent pas d'un écran de smartphone.

3. **Authentification biométrique locale (via WebAuthn / *Passkeys*) :**
   * L'empreinte digitale ou la reconnaissance faciale sert à **déverrouiller localement** la clé privée sur l'appareil de l'utilisateur (le modèle biométrique reste sur l'appareil, il n'est pas envoyé sur Internet comme un mot de passe).

4. **Liens magiques (*Magic Links*) et codes à usage unique (OTP par mail/SMS/application) :**
   * Envoi d'un lien à usage unique et à durée de vie très courte par courriel, ou d'un code temporaire.

   * *Limites à connaître :* Moins résistants au *phishing* que FIDO2/WebAuthn si un attaquant intercepte ou fait cliquer sur le lien, et sensibles à la compromission de la boîte mail (pour les liens mail) ou à l'échange de SIM / interception (pour le SMS). Ils sont donc généralement moins robustes que les *Passkeys* FIDO2.

5. **SSO d'entreprise (*Single Sign-On* — OIDC / SAML) combiné à FIDO2 / certificats :**
   * Centralise l'authentification sur un fournisseur d'identité (*Identity Provider*) durci, réduisant le nombre de points d'authentification et permettant d'imposer des *Passkeys* ou certificats sur l'ensemble des applications métiers.

## 4.2. Avantages et limites / points de vigilance du *Passwordless*

* **Avantages majeurs :**
  * Plus de mot de passe à deviner, cracker ou réutiliser entre sites.
  * Disparition des bases de mots de passe à voler côté serveur.
  * Forte protection contre l'hameçonnage grâce à la liaison au domaine (FIDO2/WebAuthn).
  * Souvent plus fluide et plus rapide pour l'utilisateur final.

* **Limites et points de vigilance :**
  * **Perte ou remplacement d'appareil :** Il faut prévoir des méthodes de récupération sécurisées (plusieurs *passkeys* enregistrées, clé de secours, procédure d'enrôlement vérifiée) sans créer une porte dérobée facile à usurper.
  * **Partage de poste ou environnements restreints :** Sur un poste partagé ou un environnement verrouillé, l'usage d'une clé matérielle ou d'un flux adapté doit être anticipé.
  * **Transition progressive :** La plupart des applications doivent cohabiter pendant une phase de transition avec des comptes existants, ce qui exige de maintenir une bonne sécurité des mots de passe restants (hachage fort type `Argon2id` / `bcrypt`, vérification contre les mots de passe compromis, MFA).

## 4.3. Exemple concret : flux WebAuthn / *Passkeys* côté client (navigateur)

Voici à quoi ressemble l'appel côté navigateur lors d'une authentification WebAuthn (`navigator.credentials.get()`) à partir d'un défi (*challenge*) fourni par le serveur :

```javascript
// 1. Le serveur fournit un challenge (décodé depuis base64url) et l'identifiant du domaine (rpId)
const optionsPubKey = {
    challenge: Uint8Array.from(atob(challengeBase64Url.replace(/-/g, '+').replace(/_/g, '/')), c => c.charCodeAt(0)),
    rpId: window.location.hostname,
    userVerification: 'preferred', // 'required' pour exiger biométrie / PIN local
    timeout: 60000
};

// 2. Le navigateur sollicite l'authentificateur (Passkey / biométrie / clé FIDO2) et signe le défi
const assertion = await navigator.credentials.get({ publicKey: optionsPubKey });

// 3. On envoie l'assertion signée au serveur pour vérification cryptographique
const reponseServeur = await fetch('/api/auth/webauthn/verify', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        id: assertion.id,
        rawId: Array.from(new Uint8Array(assertion.rawId)),
        type: assertion.type,
        response: {
            clientDataJSON: Array.from(new Uint8Array(assertion.response.clientDataJSON)),
            authenticatorData: Array.from(new Uint8Array(assertion.response.authenticatorData)),
            signature: Array.from(new Uint8Array(assertion.response.signature)),
            userHandle: assertion.response.userHandle
                ? Array.from(new Uint8Array(assertion.response.userHandle))
                : null
        }
    })
});