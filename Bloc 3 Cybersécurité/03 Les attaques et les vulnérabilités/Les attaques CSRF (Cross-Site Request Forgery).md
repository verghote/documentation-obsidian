
# 1. Présentation générale

Une attaque **CSRF** (*Cross-Site Request Forgery*, ou *falsification de requête inter-sites*) consiste à faire exécuter à une victime une **requête HTTP à son insu** vers une application web sur laquelle elle est déjà authentifiée.

L'objectif de l'attaquant est d'amener la victime (par exemple via un lien, un email, une page web ou un formulaire déclenché automatiquement) à effectuer une action non souhaitée sur un site tiers **en utilisant les privilèges et la session active de la victime**.

La vulnérabilité repose sur le fait que les navigateurs joignent automatiquement les identifiants de session (comme les cookies) lors de l'envoi de requêtes vers un domaine donné, même lorsque la requête est initiée depuis une autre origine.

> **Référence institutionnelle :** Voir l'avis de sécurité du CERT-FR : [CERTA-2008-INF-003](https://cert.ssi.gouv.fr/information/CERTA-2008-INF-003/).

> **Précision sur la *Same-Origin Policy* (SOP) :** La SOP empêche un script d'une origine tierce de **lire** la réponse d'un autre site ou d'accéder à son DOM, mais elle n'empêche pas le navigateur d'**envoyer** certaines requêtes HTTP (comme un chargement d'image, une soumission de formulaire ou une requête selon les règles CORS) ni d'inclure des ressources externes.

# 2. Scénario d'une attaque CSRF

1. **Contexte initial :** Un utilisateur est connecté à un site légitime (par exemple une banque en ligne ou un espace client) dans un onglet de son navigateur ; son cookie de session est actif.
2. **Piège :** Dans un autre onglet (ou via un contenu intégré), l'utilisateur visite une page contrôlée par un attaquant.
3. **Forge de la requête :** La page malveillante déclenche automatiquement une requête HTTP vers le site légitime (via un formulaire caché soumis automatiquement en JavaScript, une balise `<img>`, un lien ou un script). Par exemple :

```
<!-- Exemple d'appel déclenchant une requête GET vers une action sensible -->
<img src="https://site-cible.exemple/action_non_autorisee?parametre=valeur" alt="">

```

*(Note : une balise `<img>` qui pointe vers un script JS n'exécute pas ce script comme du JavaScript de page, mais provoque tout de même une requête HTTP `GET` du navigateur vers l'URL indiquée — ce qui peut déclencher une action si l'application traite des actions sensibles en `GET`).*

4. **Exécution avec les privilèges de la victime :** Le navigateur envoie la requête accompagnée du cookie de session de la victime. Le serveur, ne voyant qu'une requête authentifiée valide, exécute l'action (changement d'adresse email, virement, suppression, modification de paramètres) sans que la victime l'ait voulue.

# 3. Rappel sur les sessions et les cookies

* **Côté serveur :** Lorsqu'un utilisateur s'authentifie, le serveur crée une session (par exemple un fichier texte côté serveur ou des données stockées en session PHP) associée à un **identifiant de session** unique.
* **Côté client :** Cet identifiant est généralement transmis au navigateur dans un **cookie de session**. À chaque requête HTTP vers le domaine concerné, le navigateur renvoie automatiquement ce cookie afin que le serveur identifie la session.
* **Cycle de vie :** La session expire ou est fermée à la déconnexion, à la fermeture du navigateur (pour un cookie de session sans date d'expiration fixe) ou à l'expiration de sa durée de vie, et une nouvelle authentification génère un nouvel identifiant de session.

# 4. Protections classiques et bonnes pratiques d'hygiène

## Côté application

* **Demander une re-confirmation pour les opérations sensibles :** Comme la requête est lancée à l'insu de l'utilisateur, exiger une confirmation explicite (par exemple ressaisir le mot de passe actuel avant de le modifier, ou valider une seconde étape pour un paiement/virement) complique fortement l'exploitation automatisée.
* **Éviter les actions modifiant l'état en `GET` :** Les requêtes `GET` doivent rester idempotentes et sans effet de bord ; réserver `POST` / `PUT` / `DELETE` aux actions sensibles, combinées à des jetons anti-CSRF.

## Côté utilisateur

* Séparer les usages : ne pas mélanger dans le même navigateur ou profil les accès sensibles (banque, impôts, administration) et la navigation courante ou les espaces très exposés.
* Éviter l'option « Se souvenir de moi » lorsque ce n'est pas nécessaire, afin de limiter la persistance d'identifiants de reconnexion automatique.
* Toujours se déconnecter proprement à la fin d'une session.

# 5. Protection par jeton en session (*Synchronizer Token Pattern*)

Dans le patron ***Synchronizer Token Pattern***, le serveur génère un jeton aléatoire cryptographiquement sûr lors de l'affichage d'un formulaire ou d'une action sensible, le stocke dans la session côté serveur (`$_SESSION`), et l'injecte dans la page (champ caché `<input type="hidden">` ou variable JS).

Lors de la soumission, le serveur vérifie que le jeton reçu correspond bien à celui stocké en session (en utilisant `hash_equals()` pour éviter les attaques temporelles).

## Transmission du jeton côté client (PHP + JavaScript)

```php
<?php
// $token = Jeton::creer();
?>
<script>
    const csrfToken = <?= json_encode($token, JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT) ?>;
</script>

```

```php
const monFormulaire = new FormData();
monFormulaire.append('token', csrfToken);

fetch('ajax/ajouter.php', {
    method: 'POST',
    body: monFormulaire,
    credentials: 'same-origin'
});

```

## Classe `Jeton` (*Synchronizer Token Pattern*)

```php
<?php

declare(strict_types=1);

final class Jeton
{
    public static function creer(): string
    {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        $token = bin2hex(random_bytes(32));
        $_SESSION['token'] = $token;

        return $token;
    }

    public static function verifier(): bool
    {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        if (empty($_SESSION['token']) || !is_string($_SESSION['token'])) {
            Erreur::envoyerReponse("Le jeton de vérification n'est pas présent sur le serveur.", 'global');
            return false;
        }

        $tokenRecu = $_POST['token'] ?? null;
        if (!is_string($tokenRecu) || $tokenRecu === '') {
            Erreur::envoyerReponse("Le jeton de vérification n'a pas été transmis.", 'global');
            return false;
        }

        if (!hash_equals($_SESSION['token'], $tokenRecu)) {
            Erreur::envoyerReponse("Absence d'un jeton valide vous autorisant à réaliser cette opération.", 'global');
            return false;
        }

        return true;
    }
}

```

*(Remarque : on préfère `$_POST` à `$_REQUEST` pour les actions sensibles afin d'éviter qu'un paramètre passé accidentellement en `GET` ne soit accepté à la place d'un champ `POST`).*

# 6. Protection par double envoi (*Double Submit Cookie Pattern*)

Dans le ***Double Submit Pattern***, le serveur génère un jeton aléatoire, le place dans un cookie (avec les attributs `Secure` et `SameSite`) et l'envoie également dans le corps de la requête (champ caché ou paramètre `POST`) ou dans un en-tête dédié. Lors de la réception, le serveur compare la valeur du cookie et celle transmise dans la requête.

> **Point d'attention technique sur `HttpOnly` :** Si le jeton envoyé dans la page/formulaire doit être lu par du JavaScript côté client pour être ajouté à une requête `fetch`/Ajax, le cookie lu par JS ne peut pas être `HttpOnly` (ou bien un cookie `HttpOnly` est envoyé automatiquement par le navigateur tandis que le JS lit le jeton depuis le DOM/variable injected par le serveur). Dans tous les cas, l'attribut **`SameSite=Strict`** (ou `Lax` selon les flux) et **`Secure=true`** (en HTTPS) réduisent fortement l'envoi inter-origine des cookies.

## Classe `Jeton` (*Double Submit Pattern*)

```php
<?php

declare(strict_types=1);

final class JetonDoubleSubmit
{
    public static function creer(): string
    {
        $token = bin2hex(random_bytes(32));

        $cookieParams = [
            'expires'  => time() + 3600,
            'path'     => '/',
            'domain'   => '',
            'secure'   => true,
            'httponly' => false, // Passer à true si le jeton est injecté dans le HTML/DOM plutôt que lu par JS
            'samesite' => 'Strict',
        ];

        setcookie('csrf_token', $token, $cookieParams);

        return $token;
    }

    public static function verifier(): bool
    {
        $cookieToken = $_COOKIE['csrf_token'] ?? null;
        $requestToken = $_POST['token'] ?? null;

        if (!is_string($cookieToken) || $cookieToken === '') {
            Erreur::envoyerReponse("Le jeton CSRF n'est pas présent dans le cookie.", 'global');
            return false;
        }

        if (!is_string($requestToken) || $requestToken === '') {
            Erreur::envoyerReponse("Le jeton CSRF n'a pas été transmis dans la requête.", 'global');
            return false;
        }

        if (!hash_equals($cookieToken, $requestToken)) {
            Erreur::envoyerReponse("Le jeton CSRF est invalide ou a été falsifié.", 'global');
            return false;
        }

        return true;
    }
}

```

# 7. Politique de sécurité du contenu (*Content Security Policy* — CSP)

La **CSP** est une mesure de défense en profondeur (surtout efficace contre les failles **XSS**, qui pourraient autrement contourner ou lire des jetons côté client) qui indique au navigateur quelles sources de ressources sont autorisées à être chargées et exécutées (`default-src`, `script-src`, `style-src`, `font-src`, `img-src`, etc.).

* Autoriser uniquement `'self'` et des CDN de confiance limite les sources externes, mais si une faille XSS permet d'injecter un script dans la même origine (`'self'`), celui-ci pourrait s'exécuter.
* L'utilisation d'un **`nonce`** aléatoire généré à chaque requête (`random_bytes()`) permet de n'autoriser que les scripts *inline* portant exactement cet attribut `nonce` pour la requête en cours.

## Exemple en PHP (génération du `nonce`, rapport de violation et script autorisé)

> **Attention à l'en-tête :** `Content-Security-Policy-Report-Only` **ne bloque pas** les violations (il les signale uniquement au `report-uri` / `report-to`). Pour bloquer effectivement les ressources non autorisées en production, utilisez l'en-tête **`Content-Security-Policy`**.

```php
<?php
// À placer au début du script / autoload avant tout envoi de sortie HTML
$nonce = base64_encode(random_bytes(16));

$domaines = implode(' ', [
    'https://cdnjs.cloudflare.com',
    'https://code.jquery.com',
    'https://cdn.datatables.net',
    'https://cdn.jsdelivr.net',
]);

// Utiliser 'Content-Security-Policy' pour bloquer, ou '-Report-Only' uniquement pour tester
$cspHeader = "Content-Security-Policy-Report-Only: "
    . "default-src 'self'; "
    . "script-src 'self' {$domaines} 'nonce-{$nonce}'; "
    . "report-uri /erreur/rapport.php;";

header($cspHeader);

```

```php
<?php
// /erreur/rapport.php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $report = file_get_contents('php://input');
    // Privilégier l'écriture dans un fichier de log sécurisé plutôt qu'un envoi d'email direct à chaque rapport
    error_log('[CSP_VIOLATION] ' . $report);
    http_response_code(204);
    exit;
}

```

```html
<script nonce="<?= htmlspecialchars($nonce, ENT_QUOTES, 'UTF-8') ?>">
    // Script inline autorisé pour cette requête uniquement
</script>

```

## Configuration via `.htaccess` (Apache)

```apache
<IfModule mod_headers.c>
    Header set Content-Security-Policy "default-src 'self'; script-src 'self' https://cdn.example.com https://stackpath.bootstrapcdn.com; style-src 'self' https://cdn.example.com https://stackpath.bootstrapcdn.com; font-src 'self' https://cdn.example.com https://stackpath.bootstrapcdn.com data:; img-src 'self' https://cdn.example.com https://stackpath.bootstrapcdn.com data:;"
</IfModule>

```

* `default-src 'self'` : restreint par défaut les ressources à l'origine courante.
* `script-src` / `style-src` / `font-src` / `img-src` : restreignent respectivement les scripts, feuilles de style, polices (y compris `data:` si nécessaire) et images (y compris `data:image/...` si nécessaire) aux domaines explicitement listés.
