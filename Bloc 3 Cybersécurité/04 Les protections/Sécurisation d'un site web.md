Ce document détaille les mesures techniques à mettre en œuvre pour protéger une application web contre les vulnérabilités courantes (XSS, injection SQL, CSRF, détournement de session, etc.). Chaque mesure est illustrée par du code **PHP** et/ou **JavaScript** directement exploitable.

# 1. Auditer le code source des pages permettant la saisie d'information

Avant de déployer ou de modifier un formulaire, une page de recherche ou un point d'entrée API, il faut cartographier toutes les sources de données externes (`$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, `php://input`) et vérifier comment elles circulent jusqu'à l'affichage ou la base de données.

* **Objectif :** Repérer les variables affichées directement dans le HTML, les requêtes SQL construites par concaténation et les zones d'upload ou d'exécution.
* **Outil d'aide :** En complément d'une revue de code manuelle, des analyseurs statiques (SAST) comme **PHPStan**, **Psalm** ou **Semgrep** aident à repérer les flux de données non assainis.

# 2. Vérifier que toutes les données utilisateur sont validées côté serveur

Les contrôles HTML5 (`required`, `min`, `max`, `pattern`) ou JavaScript améliorent l'expérience utilisateur, mais **peuvent être contournés facilement** (via `curl`, Postman, Insomnia ou les outils développeur du navigateur). La validation côté serveur est obligatoire.

## Exemple en PHP (Validation stricte d'un formulaire)

```php
<?php
// Validation côté serveur des champs reçus en POST
$erreurs = [];

// 1. Validation d'un entier (ex: identifiant ou quantité)
$quantite = filter_input(INPUT_POST, 'quantite', FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 1, 'max_range' => 100]
]);
if ($quantite === false || $quantite === null) {
    $erreurs[] = "La quantité doit être un entier compris entre 1 et 100.";
}

// 2. Validation d'une adresse e-mail
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
if ($email === false || $email === null) {
    $erreurs[] = "L'adresse e-mail n'est pas valide.";
}

// 3. Validation d'un pseudo avec expression régulière (lettres, chiffres, tirets, 3 à 20 car.)
$pseudo = trim($_POST['pseudo'] ?? '');
if (!preg_match('/^[a-zA-Z0-9_-]{3,20}$/', $pseudo)) {
    $erreurs[] = "Le pseudo doit contenir entre 3 et 20 caractères alphanumériques.";
}
```

# 3. Valider et filtrer les données d'entrée pour empêcher l'exécution de scripts indésirables

Lorsqu'une application accepte du texte libre ou du contenu riche (éditeur de texte, commentaires, descriptions), il faut filtrer ou assainir les entrées selon leur usage afin d'éviter l'injection de balises ou de scripts.

## Exemple en PHP (Nettoyage d'une entrée et assainissement HTML)

```php
<?php
// Pour un champ texte simple : suppression des espaces superflus et des balises
$commentaireBrut = trim($_POST['commentaire'] ?? '');
$commentaireSansBalises = strip_tags($commentaireBrut);

// Si un contenu HTML riche est indispensable côté serveur,
// préférez une bibliothèque dédiée (ex: HTMLPurifier) plutôt que strip_tags() seul.
```

## Exemple en JavaScript (DOMPurify pour un champ de saisie riche)

```javascript
// Nécessite la bibliothèque DOMPurify chargée sur la page
const champDescription = document.querySelector('#description');
const apercu = document.querySelector('#apercu');

const optionsSanitize = {
    ALLOWED_TAGS: ['b', 'strong', 'i', 'em', 'p', 'ul', 'li', 'br'],
    ALLOWED_ATTR: [], // Aucun attribut (ni onclick, ni style, ni href)
    KEEP_CONTENT: true
};

champDescription.addEventListener('input', () => {
    const propre = DOMPurify.sanitize(champDescription.value, optionsSanitize);
    apercu.innerHTML = propre;
});
```

# 4. Échapper les données de sortie sauf exception

La règle d'or contre les failles XSS est d'**échapper systématiquement les données au moment de leur affichage**, en adaptant l'échappement au contexte (corps HTML, attribut, URL ou JSON).

## Exemple en PHP (Échappement contextuel dans un template)

```php
<?php
// Fonction utilitaire d'échappement HTML sécurisé
function e(string $valeur): string {
    return htmlspecialchars($valeur, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$nomUtilisateur = "Jean \"Dupont\" <script>alert(1)</script>";
$urlProfil = "https://exemple.com/profil?user=" . urlencode($nomUtilisateur);
?>

<!-- Affichage dans le corps HTML et dans un attribut -->
<p>Bonjour, <?= e($nomUtilisateur) ?></p>
<input type="text" name="nom" value="<?= e($nomUtilisateur) ?>">

<!-- Encodage spécifique pour une URL -->
<a href="<?= e($urlProfil) ?>">Voir le profil</a>
```

## Exemple en JavaScript (Éviter `innerHTML` pour du texte brut)

```javascript
const messageRecu = "<img src=x onerror=alert('XSS')>Bonjour";
const zoneAffichage = document.querySelector('#message');

// BON : textContent traite la chaîne comme du texte brut (aucune exécution de script)
zoneAffichage.textContent = messageRecu;

// A ÉVITER pour du texte brut : zoneAffichage.innerHTML = messageRecu;
```

# 5. Implémenter une politique de sécurité du contenu (CSP) et `X-Content-Type-Options`

La **CSP** (*Content Security Policy*) indique au navigateur quelles sources de scripts, styles, images ou connexions sont autorisées. L'en-tête **`X-Content-Type-Options: nosniff`** empêche le navigateur de deviner le type MIME d'une ressource (*MIME sniffing*).

## Exemple en PHP (En-têtes HTTP avec `nonce` pour les scripts inline)

```php
<?php
// Génération d'un nonce aléatoire unique par requête
$nonce = base64_encode(random_bytes(16));

header("Content-Security-Policy: "
    . "default-src 'self'; "
    . "script-src 'self' 'nonce-{$nonce}'; "
    . "style-src 'self' 'unsafe-inline'; "
    . "img-src 'self' data: https:; "
    . "object-src 'none'; "
    . "frame-ancestors 'none'; "
    . "base-uri 'self';"
);
header("X-Content-Type-Options: nosniff");
?>
<!DOCTYPE html>
<html lang="fr">
<body>
    <!-- Seul ce script portant le nonce exact de la requête sera exécuté -->
    <script nonce="<?= htmlspecialchars($nonce, ENT_QUOTES, 'UTF-8') ?>">
        console.log("Script légitime exécuté sous CSP.");
    </script>
</body>
</html>
```

# 6. S'assurer que toutes les bibliothèques, frameworks et plugins sont à jour

Une faille connue dans une dépendance tierce (framework PHP, plugin CMS, package npm/Composer) peut compromettre l'ensemble du site.

* **En PHP (Composer) :** Auditer les dépendances et appliquer les mises à jour de sécurité :
  ```bash
  composer audit
  composer update --with-all-dependencies
  ```
* **En JavaScript (npm) :** Vérifier les vulnérabilités connues des paquets :
  ```bash
  npm audit
  npm audit fix
  ```

# 7. Utiliser des outils d'analyse de sécurité automatisés

Les scanners automatisés permettent de détecter des configurations faibles ou des vulnérabilités courantes (XSS réfléchi, en-têtes manquants, mauvaise gestion de session) avant la mise en ligne.

* **OWASP ZAP** ou **Burp Suite :** Intercepter les requêtes HTTP/HTTPS, lancer des scans passifs/actifs sur un environnement de test autorisé et vérifier les réponses du serveur.
* **Bon réflexe :** Toujours exécuter ces tests sur un **environnement de recette/staging dédié** (jamais sur un site de production tiers sans autorisation explicite).


# 8. Effectuer des tests manuels sur les points d'entrée utilisateur

Les outils automatisés ne détectent pas toutes les failles métier ou contextuelles. Il faut tester manuellement les formulaires, paramètres d'URL, champs de recherche et API.

## Exemples de charges utiles de test (à utiliser uniquement sur vos propres applications en test)

```text
# Test d'injection de balise / événement XSS
"><script>console.log('TEST_XSS')</script>
"><img src=x onerror=console.log('TEST_XSS_IMG')>

# Test de comportement sur un paramètre SQL
' OR '1'='1
```

## Exemple en JavaScript (Test rapide en console sur un champ de formulaire)

```javascript
// Exemple de vérification côté client : s'assurer qu'un champ n'accepte pas de balises HTML
const champ = document.querySelector('#nom');
champ.value = "<script>alert(1)</script>";
champ.dispatchEvent(new Event('change', { bubbles: true }));
console.log("Valeur après traitement :", champ.value);
```

# 9. Surveiller les logs de sécurité pour détecter les activités suspectes

La journalisation permet de détecter les tentatives d'exploitation (pics d'erreurs `400`/`403`/`500`, motifs d'attaque dans les URL, connexions répétées échouées) et d'enquêter en cas d'incident.

## Exemple en PHP (Journalisation structurée d'un événement suspect)

```php
<?php
function journaliserAlerteSecurite(string $motif, array $contexte = []): void {
    $entree = [
        'date'       => date('c'),
        'ip'         => $_SERVER['REMOTE_ADDR'] ?? 'inconnue',
        'user_agent' => $_SERVER['HTTP_USER_AGENT'] ?? 'inconnu',
        'uri'        => $_SERVER['REQUEST_URI'] ?? '',
        'motif'      => $motif,
        'contexte'   => $contexte,
    ];

    // Écriture dans le journal système / fichier de logs dédié hors racine web
    error_log("[SEC_ALERT] " . json_encode($entree, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE));
}

// Exemple d'appel lors d'une tentative de connexion échouée
journaliserAlerteSecurite('ECHEC_CONNEXION', ['login_saisi' => 'admin']);
```

# 10. Ajouter des en-têtes de protection contre les principales attaques

En plus de `Content-Security-Policy` et `X-Content-Type-Options`, il est recommandé d'ajouter des en-têtes complémentaires (tout en notant que `X-XSS-Protection` est un ancien mécanisme de navigateurs obsolètes, souvent désactivé ou ignoré sur les navigateurs modernes au profit de la CSP).

## Exemple en PHP (En-têtes HTTP de sécurité)

```php
<?php
// En-tête demandé dans la liste (legacy, conservé si requis par une norme interne)
header('X-XSS-Protection: 1; mode=block');

// Empêche la mise en frame (clickjacking)
header('X-Frame-Options: DENY');

// Contrôle les informations envoyées dans l'en-tête Referer
header('Referrer-Policy: strict-origin-when-cross-origin');

// Force l'utilisation de HTTPS pendant 1 an (à activer uniquement si tout le site est en HTTPS)
header('Strict-Transport-Security: max-age=31536000; includeSubDomains');
```

# 11. Mesures complémentaires indispensables sur un site web

Pour compléter cette liste, quatre mesures techniques sont incontournables sur tout site dynamique :

## 11.1. Requêtes préparées contre l'injection SQL (PHP / PDO)

```php
<?php
// Toujours utiliser des requêtes préparées avec PDO
$stmt = $pdo->prepare('SELECT id, pseudo, mot_de_passe_hash FROM utilisateurs WHERE email = :email LIMIT 1');
$stmt->execute(['email' => $email]);
$utilisateur = $stmt->fetch(PDO::FETCH_ASSOC);
```

## 11.2. Protection contre les attaques CSRF (jeton anti-CSRF)

```php
<?php
session_start();

// Génération d'un jeton CSRF en session
if (empty($_SESSION['csrf_token'])) {
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
}

// Vérification lors d'une requête POST sensible
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $tokenRecu = $_POST['csrf_token'] ?? '';
    if (!hash_equals($_SESSION['csrf_token'], $tokenRecu)) {
        http_response_code(403);
        exit('Jeton CSRF invalide.');
    }
}
?>
<form method="POST" action="/changer-email.php">
    <input type="hidden" name="csrf_token" value="<?= htmlspecialchars($_SESSION['csrf_token'], ENT_QUOTES, 'UTF-8') ?>">
    <input type="email" name="nouvel_email" required>
    <button type="submit">Valider</button>
</form>
```

## 11.3. Sécurisation des cookies de session (`HttpOnly`, `Secure`, `SameSite`)

```php
<?php
session_set_cookie_params([
    'lifetime' => 0,
    'path'     => '/',
    'domain'   => '',
    'secure'   => true,          // Transmis uniquement en HTTPS
    'httponly' => true,          // Inaccessible via document.cookie en JavaScript
    'samesite' => 'Lax',         // Limite l'envoi inter-sites (CSRF)
]);
session_start();
```

## 11.4. Contrôle strict des fichiers téléversés (Upload)

```php
<?php
if (!empty($_FILES['document']) && $_FILES['document']['error'] === UPLOAD_ERR_OK) {
    $tmpPath = $_FILES['document']['tmp_name'];
    $tailleMax = 2 * 1024 * 1024; // 2 Mo

    if ($_FILES['document']['size'] > $tailleMax) {
        exit('Fichier trop volumineux.');
    }

    // Vérification du type MIME réel via finfo (et non l'extension fournie par le client)
    $finfo = new finfo(FILEINFO_MIME_TYPE);
    $mimeType = $finfo->file($tmpPath);
    $typesAutorises = ['application/pdf' => 'pdf', 'image/png' => 'png'];

    if (!isset($typesAutorises[$mimeType])) {
        exit('Type de fichier non autorisé.');
    }

    // Renommage aléatoire et stockage hors répertoire exécutable
    $nomSecurise = bin2hex(random_bytes(16)) . '.' . $typesAutorises[$mimeType];
    move_uploaded_file($tmpPath, '/var/uploads_prives/' . $nomSecurise);
}
```