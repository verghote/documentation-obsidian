### `? :` — opérateur ternaire classique


```php
$resultat = $condition ? 'valeur si vrai' : 'valeur si faux';
```

Signifie :

> Si `$condition` est évaluée comme **vraie**, prends `'valeur si vrai'`, sinon prends `'valeur si faux'`.

Équivalent :

```php
if ($condition) {
    $resultat = 'valeur si vrai';
} else {
    $resultat = 'valeur si faux';
}
```

Exemples :

```php
$age = 20;
echo ($age >= 18) ? 'Majeur' : 'Mineur'; // Majeur

$connecte = false;
echo $connecte ? 'Bienvenue' : 'Veuillez vous connecter'; // Veuillez vous connecter
```

**À retenir : `? :` évalue une condition complète pour choisir entre deux valeurs distinctes.**

### `?:` — ternaire raccourci ou opérateur Elvis

```php
$resultat = $valeur ?: 'valeur par défaut';
```

Signifie :

> Si `$valeur` est considérée comme **vraie** (_truthy_), prends `$valeur`, sinon prends `'valeur par défaut'`.

Équivalent :

```php
$resultat = $valeur ? $valeur : 'valeur par défaut';
```

Exemples :

```php
$nom = null;
echo $nom ?: 'Inconnu';       // Inconnu

$nom = '';
echo $nom ?: 'Inconnu';       // Inconnu

$nombre = 0;
echo $nombre ?: 10;           // 10

$nom = 'Guy';
echo $nom ?: 'Inconnu';       // Guy
```

**À retenir : `?:` évite de répéter `$valeur` lorsqu'on veut la conserver si elle est _truthy_, sinon basculer sur une valeur par défaut.**

### `??` — coalescence nulle (_null coalescing_)

```php
$resultat = $valeur ?? 'valeur par défaut';
```

Signifie :

> Si `$valeur` **existe et n'est pas `null`**, prends `$valeur`, sinon prends `'valeur par défaut'`.

Équivalent :

```php
if (isset($valeur)) {
    $resultat = $valeur;
} else {
    $resultat = 'valeur par défaut';
}
```

Exemples :

```php
$nom = null;
echo $nom ?? 'Inconnu';       // Inconnu

$nom = '';
echo $nom ?? 'Inconnu';       // ''   ← chaîne vide conservée

$nom = 0;
echo $nom ?? 'Inconnu';       // 0    ← 0 conservé
```

_(Variante d'affectation : `$valeur ??= 'valeur par défaut';` affecte la valeur par défaut uniquement si `$valeur` n'existe pas ou vaut `null`.)_

**À retenir : `??` teste uniquement l'existence (`isset`) et la nullité (`null`), sans déclencher d'avertissement sur une variable ou une clé inexistante.**

### La différence essentielle

|**Valeur de $x**|**$x ? 'A' : 'B'**|**$x ?: 'défaut'**|**$x ?? 'défaut'**|
|---|---|---|---|
|`null`|`'B'`|`'défaut'`|`'défaut'`|
|`false`|`'B'`|`'défaut'`|`false`|
|`0` / `'0'`|`'B'`|`'défaut'`|`0` / `'0'`|
|`''`|`'B'`|`'défaut'`|`''`|
|`[]`|`'B'`|`'défaut'`|`[]`|
|`'Guy'`|`'A'`|`'Guy'`|`'Guy'`|
|variable / clé inexistante|⚠️ _Warning_ + `'B'`|⚠️ _Warning_ + `'défaut'`|`'défaut'` (sans alerte)|

En résumé :

- **`? :`** → « si la condition est vraie, renvoie A, sinon B »
    
- **`?:`** → « est-ce que la valeur est considérée comme vraie (_truthy_) ? »
    
- **`??`** → « est-ce que la variable existe et n'est pas `null` ? »