
Cette documentation détaille les principales attaques menées contre les mots de passe et les empreintes (*hashes*), en clarifiant la distinction entre la **force brute**, l'**attaque par dictionnaire** (et l'usage d'une table de correspondance précalculée) et les **tables arc-en-ciel** (*rainbow tables*).


# 1. Condition préalable : attaque en ligne vs attaque hors ligne

Avant d'analyser les techniques d'attaque, il faut distinguer deux situations très différentes :

* **Attaque en ligne :** l'attaquant envoie des tentatives de connexion directement au service (formulaire web, API, SSH, base de données). Il est alors soumis aux défenses actives du système : limitation du débit (*rate-limiting*), blocage temporaire, CAPTCHA, authentification multifacteur (MFA).
* **Attaque hors ligne (*offline*) :** l'attaquant a déjà récupéré les empreintes stockées (par exemple via l'exfiltration de la table utilisateurs ou un *dump* de base de données). Il n'est plus freiné par le serveur d'authentification et teste des candidats localement sur sa propre machine ou un cluster GPU.

Les analyses ci-dessous portent principalement sur le scénario **hors ligne** à partir d'empreintes récupérées.

# 2. Attaque par force brute (*brute force*)

## Principe
L'attaque par force brute consiste à générer et tester **systématiquement toutes les combinaisons possibles** d'un jeu de caractères (minuscules, majuscules, chiffres, caractères spéciaux) jusqu'à une longueur donnée, sans s'appuyer sur une liste de mots probables.

## Caractéristiques
* **Exhaustivité :** elle finit théoriquement par trouver le mot de passe si la taille maximale explorée est suffisante et si l'on dispose d'assez de temps et de puissance de calcul.
* **Explosion combinatoire :** le nombre de combinaisons croît de façon exponentielle avec la longueur du mot de passe. Si $A$ est la taille de l'alphabet et $L$ la longueur du mot de passe, le nombre maximal de candidats est :

$$N = A^L$$

Par exemple, pour un alphabet de $95$ caractères imprimables (ASCII standard), passer d'un mot de passe de $6$ caractères ($95^6 \approx 7{,}35 \times 10^{11}$) à $10$ caractères ($95^{10} \approx 5{,}98 \times 10^{19}$) multiplie le volume maximal de combinaisons par plus de $80$ millions.


# 3. Attaque par dictionnaire et gain de temps par table précalculée

## Principe de l'attaque par dictionnaire
Au lieu de tester toutes les combinaisons théoriques possibles, l'attaque par dictionnaire s'appuie sur une **liste de mots de passe candidats probables** : mots du dictionnaire, mots de passe fréquents (`123456`, `azerty`, `password`), mots issus de fuites antérieures et variantes courantes (majuscule initiale, ajout d'une année ou d'un symbole).

## Démonstration : pourquoi une table précalculée (`mot -> empreinte`) fait gagner du temps

Supposons que l'attaquant dispose d'un dictionnaire de $D = 10\,000\,000$ mots candidats et qu'il ait récupéré une base contenant $U = 100\,000$ empreintes non salées (ou partagées).

## Cas A : Sans table précalculée (calcul à la volée pour chaque cible)
Si l'attaquant calcule l'empreinte de chaque mot du dictionnaire pour chaque utilisateur séparément, il doit effectuer au pire :

$$\text{Calculs}_{\text{sans précalcul}} = U \times D = 100\,000 \times 10\,000\,000 = 10^{12} \text{ hachages}$$

Si un hachage prend $1\,\mu\text{s}$ ($10^{-6}\text{ s}$), $10^{12}$ opérations représentent :

$$10^{12} \times 10^{-6}\text{ s} = 1\,000\,000\text{ secondes} \approx 11{,}57\text{ jours}$$

## Cas B : Avec une table précalculée de correspondance (`mot -> empreinte`)
L'attaquant calcule **une seule fois** l'empreinte de chacun des $10\,000\,000$ mots du dictionnaire et stocke les paires `(empreinte, mot)` dans une structure indexée (table de hachage ou base locale) :

1. **Phase de précalcul (faite une seule fois) :**

$$\text{Calculs}_{\text{précalcul}} = D = 10\,000\,000\text{ hachages}$$

À $1\,\mu\text{s}$ par hachage, cette phase ne prend que :

$$10\,000\,000 \times 10^{-6}\text{ s} = 10\text{ secondes}$$

2. **Phase de recherche sur les $100\,000$ empreintes volées :**
Pour chaque empreinte récupérée, l'attaquant effectue une recherche directe dans sa table précalculée (en temps quasi constant $O(1)$ ou logarithmique $O(\log D)$) au lieu de recalculer $10\,000\,000$ de hachages.

## Conclusion de la démonstration
* **Le dictionnaire** fournit la liste des mots candidats.
* **La table précalculée (`mot -> empreinte`)** évite de recalculer répétitivement les mêmes empreintes pour chaque compte ciblé : elle ramène le coût de calcul de $O(U \times D)$ à $O(D)$ (plus un coût de stockage disque/mémoire pour conserver la table).
* Cette optimisation ne fonctionne directement que si les empreintes cibles sont calculées selon **la même règle** (pas de sel unique inconnu ou différent par compte).


# 4. Tables arc-en-ciel (*rainbow tables*)

## Principe
Une **table arc-en-ciel** est une autre forme de structure précalculée à l'avance, conçue pour réduire l'**espace disque** nécessaire par rapport à une table directe qui stockerait chaque paire `(mot, empreinte)` en clair.

Au lieu de stocker toutes les paires individuellement :
* On part d'un mot candidat $m_0$.
* On applique une fonction de hachage $H$ pour obtenir une empreinte $h_1 = H(m_0)$.
* On applique une **fonction de réduction** $R$ qui transforme l'empreinte $h_1$ en un nouveau mot candidat $m_1 = R(h_1)$, puis on recommence sur plusieurs étapes ($H$, puis $R$, puis $H$, etc.).
* On ne conserve sur le disque que **le début et la fin de chaque chaîne**.

## Comparaison : table de correspondance directe vs table arc-en-ciel

| Critère | Table de correspondance (`mot -> empreinte`) | Table arc-en-ciel (*rainbow table*) |
| :--- | :--- | :--- |
| **Données stockées** | Chaque paire `(mot, empreinte)` | Uniquement le début et la fin de chaînes de calcul |
| **Espace disque** | Important (proportionnel au nombre d'entrées stockées) | Réduit (compromis espace / temps) |
| **Temps de recherche** | Très rapide (consultation directe) | Plus coûteux (nécessite de recalculer des portions de chaîne pour vérifier une correspondance) |
| **Sensibilité au sel unique** | Inopérante directement si chaque compte a un sel différent | Inopérante directement sans adapter les chaînes au sel de chaque cible |

# 5. Synthèse comparative des trois approches

| Approche | Stratégie de recherche | Rôle du précalcul |
| :--- | :--- | :--- |
| **Force brute** | Teste toutes les combinaisons possibles jusqu'à une longueur donnée | Faible en général (l'espace combinatoire est trop vaste pour être entièrement précalculé) |
| **Attaque par dictionnaire** | Teste des mots probables et leurs variantes courantes | **Central** : une table précalculée `mot -> empreinte` permet de calculer les empreintes du dictionnaire une seule fois et de les réutiliser pour plusieurs cibles |
| **Tables arc-en-ciel** | Utilise des chaînes `hash -> réduction` compressées | **Fondamental** : structure précalculée compressée sur disque pour retrouver un candidat à partir d'une empreinte |