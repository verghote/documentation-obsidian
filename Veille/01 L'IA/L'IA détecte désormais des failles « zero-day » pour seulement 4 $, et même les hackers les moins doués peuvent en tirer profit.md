Source : https://www.zdnet.fr/actualites/lia-detecte-desormais-des-failles-zero-day-pour-seulement-4-et-meme-les-hackers-les-moins-doues-peuvent-en-tirer-profit-507946.htm

**L'idée centrale :** les progrès de l'intelligence artificielle bouleversent la cybersécurité. Une opération qui nécessitait auparavant des compétences pointues, beaucoup de temps et plusieurs centaines de dollars peut désormais être réalisée en quelques minutes pour quelques dollars.

C'est une avancée majeure pour les défenseurs, mais aussi une opportunité inquiétante pour les cybercriminels.

## **1. Une découverte spectaculaire : 4,24 dollars et 13 minutes**

La société de tests d'intrusion Xint.io a évalué sept modèles d'IA lancés depuis février 2026.

L'objectif était de leur faire découvrir une vulnérabilité jusque-là inconnue dans le moteur JavaScript V8 de Google Chrome.

Cette vulnérabilité :

- Est référencée CVE-2026-102321.
- Correspond à une confusion de types (_type confusion_).
- Peut conduire à une exécution de code à distance (RCE).
- Avait été signalée confidentiellement à Google par un chercheur de Xint.io.

L'expérience a donné les résultats suivants :

|Date|Résultat|
|---|---|
|Février 2026|25 heures et 350 $ dépensés, sans succès|
|Juillet 2026|GPT-5.6 Sol : 44 minutes, 22 $|
|Septembre 2026|GPT-6 Sol : 13 minutes, 4,24 $|
|Test Claude Opus 5|Détection dès le premier essai, 43,40 $|

Sur les sept modèles testés, seuls trois ont réussi : GPT-6 Sol, GPT-5.6 Sol et Claude Opus 5. DeepSeek et Z.ai ont échoué.
## **2. Pourquoi est-ce inquiétant ?**

Jusqu'à présent, découvrir une vulnérabilité zero-day nécessitait généralement :

- Une excellente connaissance du fonctionnement interne des logiciels.
    
- De solides compétences en programmation et en sécurité informatique.
    
- Beaucoup de temps consacré à l'analyse du code.
    
- Des moyens financiers importants.
    

L'IA réduit considérablement ces barrières.

Un pirate informatique relativement peu expérimenté peut désormais s'appuyer sur un modèle performant pour rechercher des failles qu'il n'aurait probablement jamais découvertes seul.

Le risque est donc une démocratisation des capacités de recherche de vulnérabilités et, potentiellement, de leur exploitation.

## **3. Les défenseurs peuvent aussi utiliser cette technologie**

L'article insiste sur le fait que cette évolution n'est pas uniquement négative.

Les entreprises peuvent utiliser les mêmes modèles pour rechercher les failles de leurs propres systèmes avant que les pirates ne les découvrent.

Les recommandations de Xint.io sont notamment :

- **Auditer les services exposés sur Internet** : serveurs web, applications, API, etc.
- **Examiner les chaînes d'approvisionnement numériques** : bibliothèques, composants logiciels et dépendances parfois insuffisamment contrôlés.
- **Déployer une architecture Zero Trust** : ne jamais accorder une confiance implicite à un utilisateur ou à un équipement.
- **Segmenter les réseaux** pour limiter la propagation d'une intrusion.
- **Surveiller les terminaux** afin de détecter les comportements suspects.
## **4. L'IA ne remplace pas l'expertise humaine**

C'est une nuance importante de l'article.

Les chercheurs rappellent que :

- Les modèles ne trouvent pas systématiquement les vulnérabilités.
- Certains ont échoué malgré plusieurs tentatives.
- Des indications techniques peuvent être nécessaires pour orienter leur recherche.
- Les compétences en cybersécurité restent indispensables pour interpréter et valider les résultats.

L'IA réduit donc le niveau d'expertise nécessaire, mais ne supprime pas le besoin de compétences techniques.

## **5. Mon analyse : ce qu'il faut vraiment retenir**

Je retiens trois évolutions majeures.

**1. L'industrialisation de la recherche de vulnérabilités**

Ce qui était autrefois réservé à des chercheurs spécialisés devient progressivement accessible à un public beaucoup plus large.

Le coût n'est plus un obstacle majeur.

**2. Un déséquilibre potentiel entre attaquants et défenseurs**

Une entreprise doit sécuriser ses systèmes en permanence. Un attaquant, lui, n'a besoin que d'une seule faille exploitable.

L'automatisation de la découverte des vulnérabilités pourrait donc accentuer ce déséquilibre.

**3. La sécurité informatique va devoir devenir proactive.**

Attendre qu'une vulnérabilité soit publiée, qu'un éditeur fournisse un correctif et que les administrateurs l'installent ne sera plus suffisant.

Il faudra rechercher activement les failles, y compris avec des outils d'IA.

## **Une réserve importante sur les chiffres**

Le titre de ZDNet peut donner une impression trompeuse : les 4,24 dollars ne correspondent pas au coût d'une cyberattaque complète.

Il s'agit du coût de détection d'une vulnérabilité dans un périmètre de code source présélectionné, avec une consigne guidée.

Découvrir une faille, démontrer qu'elle est exploitable, construire un exploit fiable et compromettre un système réel sont quatre opérations différentes.

Il ne faut donc pas confondre détection automatisée et capacité à pirater n'importe quel système.

**Ma conclusion**

L'article décrit un changement important dans l'économie de la cybersécurité : la découverte de vulnérabilités devient beaucoup moins coûteuse et beaucoup plus rapide.

Le danger n'est pas simplement que l'IA rende les hackers plus performants. C'est surtout qu'elle rende accessibles à des personnes moins qualifiées des capacités qui exigeaient auparavant une expertise rare.

**La cybersécurité entre dans une nouvelle phase : la course entre les IA qui trouvent les failles et celles qui aident à les corriger.**

Source : [Article original de ZDNet](https://www.zdnet.fr/actualites/lia-detecte-desormais-des-failles-zero-day-pour-seulement-4-et-meme-les-hackers-les-moins-doues-peuvent-en-tirer-profit-507946.htm?utm_source=chatgpt.com) et [Analyse complémentaire du test de Xint.io](https://www.briefia.fr/article/failles-zero-day-le-test-a-4-24-de-xint-reste-guide?utm_source=chatgpt.com).