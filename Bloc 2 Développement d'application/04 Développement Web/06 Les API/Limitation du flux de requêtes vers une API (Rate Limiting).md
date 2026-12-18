Limiter le flux de requêtes (_rate limiting_ ou _throttling_) consiste à encadrer le nombre d'appels qu'un client ou un système peut envoyer vers une API sur une période donnée. Ce mécanisme protège la disponibilité du service, prévient l'épuisement des ressources (CPU, mémoire, connexions base de données), limite les coûts d'infrastructure et freine les abus (force brute, _scraping_ intensif, saturation applicative).

## 1. Les différents systèmes et niveaux de limitation

En architecture logicielle et réseau, la limitation de débit peut être mise en œuvre à plusieurs couches complémentaires :

- **Couche périmétrique / Edge (CDN, WAF, pare-feu applicatif) :** bloque ou ralentit les volumes anormaux au plus près de l'utilisateur avant qu'ils n'atteignent les serveurs applicatifs. Idéal pour absorber les pics massifs ou les trafics indésirables en amont.
    
- **API Gateway / Reverse proxy (Nginx, Kong, Envoy, Cloudflare, etc.) :** centralise les règles de quota, d'authentification et de débit pour l'ensemble des microservices, sans dupliquer cette logique dans chaque application.
    
- **Middleware applicatif (dans le code de l'API) :** applique des règles fines liées au contexte métier (rôle utilisateur, plan tarifaire, endpoint sensible comme `/login` ou `/export`).
    
- **Magasin partagé d'état (Redis, Memcached, base dédiée) :** conserve les compteurs, jetons ou horodatages de manière centralisée et rapide afin que plusieurs instances d'une API appliquent les mêmes limites de façon cohérente.
    
- **Limitation de concurrence (_concurrency limiting_) :** au lieu de compter uniquement des requêtes par unité de temps, borne le nombre de requêtes traitées **simultanément** (utile pour les endpoints longs ou coûteux).
    

### Critères de ciblage (clés de limitation)

Une règle de limitation s'appuie sur une clé d'identification :

- **Clé API (`api_key`) ou identifiant client :** adapté aux intégrations partenaires ou aux quotas par abonnement.
    
- **Identifiant utilisateur (`user_id` / jeton JWT) :** pertinent pour isoler le comportement d'un compte authentifié.
    
- **Adresse IP (ou plage IP) :** utile pour les routes publiques ou anonymes, avec vigilance lorsqu'un réseau partagé (NAT, établissement, entreprise) regroupe de nombreux utilisateurs légitimes.
    
- **Clé composite :** combinaison par exemple de `user_id` + `route` ou `ip` + `endpoint` pour durcir les zones sensibles.
    

## 2. Présentation détaillée des algorithmes de _rate limiting_

### A. _Token Bucket_ (Seau à jetons)

**Principe :** un « seau » d'une capacité maximale $C$ contient des jetons. De nouveaux jetons sont ajoutés à un rythme constant $r$ (par exemple $5\text{ jetons/seconde}$), sans jamais dépasser la capacité $C$. Chaque requête entrante consomme $1$ jeton (ou davantage selon son coût).

**Fonctionnement étape par étape :**

1. À l'arrivée d'une requête, on calcule les jetons générés depuis la dernière mise à jour : $\min(C,\; \text{jetons\_actuels} + \Delta t \times r)$.
    
2. Si le nombre de jetons disponibles est supérieur ou égal au coût de la requête, on retire ce coût et la requête est acceptée.
    
3. Sinon, la requête est rejetée (souvent avec un code HTTP `429 Too Many Requests`) ou mise en attente.
    

**Comportement face aux rafales (_bursts_) :** autorise des pics ponctuels jusqu'à la capacité $C$ si des jetons ont été accumulés pendant une période calme, tout en maintenant une moyenne bornée par $r$.

- **Avantages :** souple, économe en mémoire (quelques variables par clé : jetons restants, horodatage du dernier remplissage), très répandu pour les API publiques.
    
- **Inconvénients :** tolère des rafales instantanées pouvant solliciter brièvement le backend si $C$ est élevé.
    

### B. _Leaky Bucket_ (Seau percé / file à débit constant)

**Principe :** les requêtes arrivent dans une file d'attente (le « seau ») de capacité maximale $B$ et sont traitées ou évacuées à un **débit constant** $d$ (la « fuite » en bas du seau).

**Fonctionnement étape par étape :**

1. Une requête arrive : si la file contient moins de $B$ éléments, elle est ajoutée.
    
2. Si la file est pleine, la requête excédentaire est rejetée (`429`).
    
3. Un worker ou un mécanisme cadencé extrait et traite les requêtes à cadence régulière $d$.
    

**Comportement face aux rafales (_bursts_) :** lisse le trafic en sortie. Même si 50 requêtes arrivent d'un coup, le service en aval ne reçoit qu'un flux régulier.

- **Avantages :** protège efficacement les systèmes en aval sensibles aux variations brusques de charge et garantit un débit de sortie régulier.
    
- **Inconvénients :** peut ajouter de la latence aux requêtes en attente et rejette les surplus dès que la file est saturée.
    

### C. _Fixed Window Counter_ (Compteur à fenêtre fixe)

**Principe :** l'axe du temps est découpé en intervalles fixes et disjoints (par exemple chaque minute pleine : `12:00:00`–`12:00:59`, puis `12:01:00`–`12:01:59`). Chaque fenêtre possède un compteur incrémenté à chaque requête.

**Fonctionnement étape par étape :**

1. On identifie la fenêtre courante associée à l'instant de la requête.
    
2. Si le compteur de cette fenêtre est inférieur à la limite $L$, on l'incrémente de $1$ et on accepte la requête.
    
3. Si la limite $L$ est atteinte, les requêtes suivantes sont rejetées jusqu'au début de la fenêtre suivante, où le compteur repart à zéro.
    

**Limite classique (effet de bord aux frontières) :** avec une limite de $100\text{ requêtes/minute}$, un client peut envoyer $100$ requêtes à `12:00:59` puis $100$ autres à `12:01:01` — soit $200$ requêtes en $2\text{ secondes}$ — sans dépasser le quota de chaque fenêtre prise isolément.

- **Avantages :** très simple à implémenter et très léger en mémoire (un entier par clé et par fenêtre, souvent avec expiration automatique).
    
- **Inconvénients :** pics possibles à cheval sur deux fenêtres et concentration du trafic juste après chaque réinitialisation.
    

### D. _Sliding Window Log_ (Journal à fenêtre glissante)

**Principe :** au lieu de découper le temps en blocs fixes, on enregistre l'horodatage (_timestamp_) exact de chaque requête acceptée pour évaluer la charge sur la fenêtre glissante $[t - W,\; t]$ de durée $W$.

**Fonctionnement étape par étape :**

1. À l'arrivée d'une requête à l'instant $t$, on purge tous les horodatages antérieurs à $t - W$.
    
2. On compte le nombre d'horodatages restants dans la fenêtre.
    
3. Si ce compte est inférieur à la limite $L$, on ajoute $t$ au journal et on accepte la requête ; sinon, on la rejette.
    

- **Avantages :** précision exacte sur n'importe quel intervalle glissant, sans effet de bord aux frontières de fenêtres.
    
- **Inconvénients :** consommation mémoire et coût de nettoyage proportionnels au volume de requêtes.
    

### E. _Sliding Window Counter_ (Compteur à fenêtre glissante pondérée)

**Principe :** combine la légèreté des compteurs à fenêtre fixe et la régularité d'une fenêtre glissante en pondérant le compteur de la fenêtre précédente selon le chevauchement temporel avec la fenêtre courante.

**Fonctionnement étape par étape :**

1. Pour une fenêtre de durée $W$ (par exemple $60\text{ secondes}$), on mesure la fraction $\alpha$ de la fenêtre précédente encore incluse dans la fenêtre glissante courante (par exemple, à $15\text{ secondes}$ dans la fenêtre actuelle, $45/60 = 0{,}75$ de la fenêtre précédente est encore dans la fenêtre glissante de $60\text{ secondes}$).
    
2. On estime le volume courant par :
    
    $$\text{estimation} = \text{compteur\_précédent} \times \alpha + \text{compteur\_actuel}$$
    
3. Si $\text{estimation} < L$ (ou $\text{estimation} + 1 \le L$), on incrémente `compteur_actuel` et on accepte la requête ; sinon, on la rejette.
    

- **Avantages :** très bon compromis entre précision, faible empreinte mémoire et haut débit en production.
    
- **Inconvénients :** estimation approchée (suppose une répartition uniforme des requêtes dans la fenêtre précédente).
    

## 3. Tableau comparatif des algorithmes

|**Algorithme**|**Gestion des rafales (bursts)**|**Précision temporelle**|**Empreinte mémoire**|**Cas d'usage typique**|
|---|---|---|---|---|
|**Token Bucket**|Autorise des rafales jusqu'à la capacité du seau|Moyenne (rythme moyen contrôlé)|Faible|API publiques, quotas avec pics légitimes|
|**Leaky Bucket**|Lisse le trafic à débit constant|Moyenne (sortie régulière)|Faible à moyenne|Protection d'un service aval fragile, régulation de flux|
|**Fixed Window**|Risque de pic $2\times$ aux frontières|Faible aux bords de fenêtre|Très faible|Quotas simples, prototypage, limites larges|
|**Sliding Window Log**|Contrôlée strictement sur $[t - W,\; t]$|Très élevée (exacte)|Élevée (stocke les _timestamps_)|Limites strictes à faible/moyen volume|
|**Sliding Window Counter**|Atténue les effets de bord|Bonne (pondération glissante)|Faible (deux compteurs)|API en production recherchant un équilibre performance/précision|

## 4. Bonnes pratiques d'implémentation et d'exploitation

- **Opérations atomiques en environnement distribué :** lorsque plusieurs nœuds partagent un store comme Redis, l'incrémentation, la vérification et l'expiration doivent être exécutées de manière atomique (par exemple via un script Lua) afin d'éviter les conditions de course (_race conditions_).
    
- **Réponses HTTP explicites :** retourner `429 Too Many Requests` en cas de dépassement, accompagné idéalement de l'en-tête `Retry-After` (délai d'attente conseillé en secondes) et d'en-têtes de quota (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`).
    
- **Stratégie de réessai côté client :** encourager les clients à utiliser un recul exponentiel avec gigue (_exponential backoff with jitter_) plutôt que de réessayer à intervalle fixe, afin d'éviter l'effet de troupeau (_thundering herd_).
    
- **Fail-open vs fail-close :** définir ce que fait l'API si le store de comptage est temporairement indisponible — privilégier la disponibilité (`fail-open`) sur des lectures non critiques, ou la prudence (`fail-close`) sur des routes sensibles comme l'authentification.