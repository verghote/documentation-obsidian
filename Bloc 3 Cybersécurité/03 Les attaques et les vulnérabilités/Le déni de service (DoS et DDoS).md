
# 1. Présentation et mécanismes d'attaque

Une attaque par **déni de service** (*Denial of Service* ou **DoS**) vise à rendre un service, un réseau, un serveur ou une application **indisponible** pour les utilisateurs légitimes en épuisant ses ressources (bande passante, CPU, mémoire, connexions simultanées ou files d'attente). Elle porte directement atteinte au critère de **Disponibilité** de la sécurité informatique.

## Les deux grands modes d'action d'une attaque DoS

1. **La saturation volumétrique (quantité encombrante de trafic) :**
   L'attaquant envoie une masse considérable de requêtes ou de données à un rythme que le réseau, le serveur ou l'application ne peut pas absorber. Il en résulte une forte latence, une perte de paquets, un ralentissement généralisé ou l'indisponibilité complète du service.

2. **L'envoi de paquets malformés ou exploitant une faiblesse logique/mémoire :**
   L'attaquant transmet des paquets anormaux, erronés ou mal structurés que la cible peine à traiter ou rejette de manière coûteuse. Un cas classique est le **débordement de tampon** (*buffer overflow*) : l'envoi d'une charge dépassant la taille prévue dans une zone mémoire tampon peut provoquer le plantage (*crash*) du processus ou du serveur.

## De DoS à DDoS : l'attaque distribuée et les réseaux de zombies

Une attaque par **déni de service distribué** (*Distributed Denial of Service* ou **DDoS**) poursuit le même objectif qu'une attaque DoS, mais s'appuie sur **de très nombreuses sources réparties et coordonnées**.

```text
[ Attaquant ]
      │
      ▼
[ Serveurs de commande / gestionnaires (C2) ]
      │
      ├──► [ Machine zombie 1 ] ──┐
      ├──► [ Machine zombie 2 ] ──┼──► [ Cible : Web, DNS, Mail, Cloud... ]
      └──► [ Machine zombie N ] ──┘
```

* **Constitution du réseau de zombies (*Botnet*) :** L'attaquant compromet un grand nombre d'hôtes (ordinateurs, serveurs mal sécurisés, objets connectés/IoT) appelés **zombies**, souvent orchestrés via des serveurs de contrôle/gestionnaires. Le botnoet est donc un vecteur d'attaque.
* **Propagation continue :** Les machines compromises scannent et infectent constamment de nouveaux hôtes pour élargir le réseau de zombies.
* **Déclenchement coordonné :** Une fois le réseau prêt, l'attaquant ordonne aux gestionnaires de diriger simultanément un flux massif vers la cible : un serveur web, un serveur d'applications, un serveur **DNS**, un serveur de messagerie ou une infrastructure **Cloud**.

> **Pourquoi est-ce un risque majeur ?** Les attaques DoS/DDoS peuvent interrompre l'activité en quelques instants, engendrant des pertes financières, une dégradation de l'image et des perturbations opérationnelles importantes. De plus, la location de services d'attaque (*booters* / *stressers*) ou l'utilisation d'outils existants rendent ces attaques accessibles même à des personnes peu qualifiées techniquement.



# 2. Comment se protéger contre les attaques DoS et DDoS ?

Aucune mesure isolée ne suffit à garantir une protection absolue. Une défense efficace combine plusieurs couches de protection adaptées à l'architecture et aux moyens de l'organisation :

## Architecture, absorption et filtrage réseau/applicatif

* **Utiliser un CDN (*Content Delivery Network*) :** Répartit et met en cache les contenus sur de nombreux nœuds géographiques, permettant d'absorber une grande part du trafic et de filtrer des requêtes avant qu'elles n'atteignent le serveur d'origine.
* **Déployer un WAF (*Web Application Firewall*) :** Analyse le trafic HTTP/HTTPS pour détecter et bloquer des comportements ou motifs suspects au niveau applicatif.
* **Recourir à des solutions anti-DDoS spécialisées :** Des plateformes dédiées (par exemple Cloudflare, Akamai ou AWS Shield) proposent des mécanismes d'atténuation à grande échelle et de nettoyage du trafic.
* **Dimensionner et faire évoluer la capacité (*scalability*) :** Prévoir des ressources suffisantes et une élasticité (montée en charge automatique / *auto-scaling*) pour absorber les pics de trafic légitimes comme une partie des surcharges.
* **Segmenter l'infrastructure :** Isoler les composants critiques (bases de données, services internes, administration) afin d'éviter qu'une saturation ou un incident sur un front-end n'entraîne la chute de l'ensemble du système.

## Contrôle du débit, filtrage et authentification

* **Implémenter la limitation de débit (*Rate Limiting*) :** Plafonner le nombre de requêtes autorisées par adresse IP, utilisateur ou jeton sur une fenêtre de temps donnée.
* **Filtrer le trafic et les paquets :** Configurer pare-feux et routeurs pour rejeter les paquets non conformes, les protocoles/ports inutiles et les sources manifestement malveillantes.
* **Utiliser la géolocalisation IP (avec prudence) :** Restreindre ou filtrer l'accès depuis des zones géographiques sans activité légitime connue (en gardant à l'esprit les limites liées aux VPN et aux déplacements d'utilisateurs).
* **Renforcer l'authentification et ajouter des défis (CAPTCHA / challenge JS) :** Protéger les formulaires sensibles, connexions ou actions coûteuses contre les scripts automatisés.

## Configuration, supervision et préparation

* **Configurer et durcir les serveurs :** Ajuster les limites de connexions, timeouts, files d'attente et paramètres réseau pour résister à l'épuisement des ressources.
* **Maintenir les systèmes à jour :** Appliquer rapidement les correctifs de sécurité afin de réduire les vulnérabilités exploitables (notamment celles menant à un *crash* ou une prise de contrôle).
* **Monitorer le trafic en temps réel :** Suivre les métriques (bande passante, connexions actives, codes HTTP `429`/`503`, charge CPU/mémoire) et configurer des alertes précoces.
* **Préparer un plan de réponse aux incidents :** Définir à l'avance les rôles, procédures d'escalade, bascules de secours et communications en cas d'indisponibilité prolongée.

# 3. Les difficultés et limites de la protection

Protéger un service contre le déni de service se heurte à deux défis majeurs :

1. **Distinguer le « bon » trafic du « mauvais » trafic :**
   Lorsqu'un *botnet* envoie des requêtes conformes au protocole HTTP/TCP depuis des milliers d'adresses IP différentes, il est souvent difficile de séparer immédiatement un visiteur légitime d'un requêteur malveillant — surtout lors d'un pic d'affluence réel (événement, promotion, actualité).

2. **Le risque de faux positifs et leurs conséquences :**
   Des règles de blocage trop agressives provoquent des **faux positifs** (blocage d'utilisateurs légitimes). Les effets peuvent être lourds :
   * blocage de l'accès pour de vrais clients ou collaborateurs ;
   * blocage de sa propre adresse IP ou d'une plage réseau légitime (par exemple un proxy d'entreprise ou un fournisseur d'accès partageant une IP) ;
   * inscription d'une adresse IP sur une liste noire (*blacklist*), compliquant ensuite la délivrabilité ou l'accès à d'autres services.


# 4. Quelques exemples d'attaques

En fin d'année 2025, Cloudflare a rapporté l'absorption d'une attaque volumétrique atteignant **31,4 térabits par seconde (Tbps)**, après d'autres pics majeurs (notamment autour de **11,5 Tbps** sur une fenêtre très courte de 35 secondes, puis **29,7 Tbps** et **14,1 milliards de paquets par seconde** attribués au botnet _Aisuru_).

En Octobre 2023 Google a mitigé une attaque applicative (couche 7) dépassant **398 millions de requêtes par seconde (rps)** en exploitant une vulnérabilité zero-day liée au multiplexage de flux HTTP/2 (le client ouvre un flux, envoie une requête et envoie immédiatement une trame `RST_STREAM` pour annuler, forçant le serveur à travailler sans attendre la réponse). Cloudflare et AWS ont également subi et absorbé des campagnes similaires à très haut débit.

Pour limiter l'effet voir, ces entreprises répartissent le traffic réseau sur des centaines de points de présence mondiaux.

Ils appliquent automatiquement et en quelques secondes les règles d'atténuation (filtrage UDP, _rate-limiting_, empreintes dynamiques)
Une intervention humaine manuelle serait beaucoup trop lente car beaucoup de ces attaques durent moins d'une minute ou quelques minutes

