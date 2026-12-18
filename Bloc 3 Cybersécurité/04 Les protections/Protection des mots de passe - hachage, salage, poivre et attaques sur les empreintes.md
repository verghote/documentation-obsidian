# Protection des mots de passe : hachage, salage et poivre

Cette documentation présente les mécanismes fondamentaux de protection des mots de passe côté serveur et base de données : **fonction de hachage adaptée**, **salage** (*salt*) et **poivre** (*pepper*), ainsi que leurs limites exactes lorsqu'une base de données est compromise.

# 1. Pourquoi le hachage seul ne suffit pas

Stocker un mot de passe en clair est à proscrire : toute lecture non autorisée de la base expose immédiatement les identifiants.

Utiliser une fonction de hachage est indispensable, mais **un hachage simple et rapide** (comme MD5, SHA-1 ou SHA-256 utilisé seul) présente deux faiblesses majeures pour des mots de passe :
1. **Trop rapide :** un GPU moderne peut calculer des milliards de SHA-256 par seconde, ce qui accélère considérablement les attaques hors ligne.
2. **Déterministe sans sel :** le même mot de passe produit toujours exactement la même empreinte. Deux utilisateurs ayant le même mot de passe ont la même empreinte, et des tables précalculées génériques peuvent être utilisées.

C'est pourquoi on privilégie des fonctions **lentes et paramétrables** conçues pour les mots de passe, telles que **Argon2id**, **bcrypt** ou **PBKDF2**, combinées au **salage** et, selon l'architecture, au **poivre**.

# 2. Le salage (*salt*)

## Définition et fonctionnement
Le **salage** consiste à générer une valeur aléatoire unique (le *salt*) pour chaque enregistrement / mot de passe, puis à la combiner avec le mot de passe avant le calcul de l'empreinte.

* **Unicité :** chaque utilisateur (ou chaque changement de mot de passe) reçoit un sel différent.
* **Stockage :** le sel n'est pas un secret caché ; il est stocké à côté de l'empreinte (ou intégré directement dans la chaîne formatée produite par l'API de hachage, comme en PHP avec `password_hash()`).

Exemple de format produit par `password_hash()` (avec `bcrypt`) :

```text
$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi
```

* `$2y$` : algorithme (`bcrypt`)
* `10$` : facteur de coût ($\text{cost} = 10$, soit $2^{10} = 1024$ tours)
* `92IXUNpkjO0rOQ5byMi.Ye` : sel aléatoire propre à cette empreinte
* `4oKoEa3Ro9llC/.og/at2.uheWG/igi` : résultat du hachage

## Ce que le salage apporte réellement

* **Neutralise les tables précalculées génériques (dont les *rainbow tables* standards) :** une table construite sans ce sel ne correspond pas aux empreintes générées.
* **Masque les mots de passe identiques entre utilisateurs :** deux comptes ayant le même mot de passe produisent deux empreintes distinctes.
* **Oblige à traiter chaque cible séparément :** l'attaquant doit intégrer le sel propre à chaque ligne lorsqu'il teste des candidats.

## Ce que le salage NE fait PAS si la base est récupérée

C'est un point crucial : **si l'attaquant a récupéré la base de données, le salage n'augmente pas le temps de calcul d'une attaque par force brute ou par dictionnaire sur un compte donné :**
1. **Le sel est accessible avec l'empreinte :** l'attaquant lit le sel directement dans la base (ou dans la chaîne du *hash*) et l'utilise dans ses tests.
2. **La longueur du sel n'allonge pas le mot de passe à deviner :** ajouter un sel long ne modifie pas la taille du mot de passe choisi par l'utilisateur ; l'espace de recherche du mot de passe reste identique.
3. **Le sel ne ralentit pas l'exécution du hachage :** le ralentissement provient des paramètres de coût de l'algorithme lent (temps/itération/mémoire), pas de la présence d'un sel.

# 3. Le poivre (*pepper*)

## Définition et fonctionnement
Le **poivre** est une valeur secrète (clé aléatoire forte) **commune à l'application ou à l'environnement**, qui **n'est pas stockée dans la base de données** (par exemple placée dans une variable d'environnement, un fichier de configuration hors webroot/hors dump SQL ou un gestionnaire de secrets).

L'application combine le mot de passe avec le poivre (par exemple via un HMAC avec une clé secrète) avant d'appeler la fonction de hachage salée :

```php
<?php
$pepper = getenv('APP_PEPPER'); // Secret conservé hors de la base de données
$motDePassePrepare = hash_hmac('sha256', $motDePasseSaisi, $pepper);
$hash = password_hash($motDePassePrepare, PASSWORD_DEFAULT);
```

## Ce que le poivre apporte (et ses limites)

* **Protection en cas de fuite de la base seule :** si un attaquant récupère uniquement la base de données (empreintes + sels) sans obtenir le secret applicatif (`APP_PEPPER`), il ne peut pas reproduire la transformation complète ni vérifier ses candidats hors ligne.
* **Limite en cas de compromission globale :** si l'attaquant compromet également le serveur d'application, la configuration ou le coffre où réside le poivre, il récupère le secret et retrouve la capacité de tester des candidats hors ligne (en tenant compte du coût de la fonction de hachage).
* **Gestion opérationnelle :** changer le poivre (*rotation*) impose une stratégie de transition (par exemple conserver l'ancien poivre pour vérifier les anciens *hashs* et ré-hacher progressivement lors des connexions).


# 4. Comparatif : sel (*salt*) vs poivre (*pepper*)

| Critère | Sel (*salt*) | Poivre (*pepper*) |
| :--- | :--- | :--- |
| **Portée** | Unique par mot de passe / utilisateur | Commun à l'application / au service |
| **Confidentialité** | Non secret (stocké avec l'empreinte) | Secret (conservé hors de la base de données) |
| **Emplacement** | Base de données (souvent inclus dans la chaîne du *hash*) | Variable d'environnement / secret manager / config serveur |
| **Fuite de la base seule** | Empêche les tables précalculées génériques et regroupe les doublons | Bloque en plus la reconstruction des empreintes tant que le secret reste hors base |
| **Fuite base + serveur** | Le sel est connu, comme d'habitude | Le poivre est exposé ; la résistance repose alors sur la robustesse du mot de passe et le coût du hachage |

# 5. Bonnes pratiques recommandées

1. **Utiliser un algorithme moderne dédié aux mots de passe** (comme `Argon2id` ou `bcrypt`) avec un coût calibré selon les capacités matérielles du serveur.
2. **Toujours saler** chaque empreinte aléatoirement (géré nativement par les fonctions standards de hachage de mots de passe).
3. **Ajouter un poivre** stocké hors base de données si l'architecture le permet et si la gestion du secret est maîtrisée.
4. **Exiger des mots de passe suffisamment longs** et protéger l'authentification en ligne (MFA, limitation des tentatives, surveillance des journaux).