### A. Le principe

Le Vibe Coding consiste à dialoguer directement avec un agent IA en langage naturel pour lui demander de développer une application ou une fonctionnalité.

Par exemple :

> Ajoute un bouton de connexion sur la page d'accueil et crée le mécanisme d'authentification correspondant.

L'agent réalise le travail sans que l'utilisateur ait besoin d'écrire lui-même le code.

L'intervenant rappelle que cette approche a été popularisée par Andrej Karpathy en 2025.

### B. Les avantages du Vibe Coding

- La barrière d'entrée technique disparaît en grande partie.
    
- Il devient possible de développer des prototypes très rapidement.
    
- Les cycles de développement et de démonstration sont considérablement accélérés.
    
- Les utilisateurs peuvent expérimenter directement leurs idées.
    
- La boucle de feedback devient extrêmement rapide.
    

Une personne qui ne sait pas programmer peut désormais demander à une IA de construire une application.

C'est une évolution majeure, mais elle comporte quatre risques importants.

### C. Les quatre problèmes identifiés

1. La perte de mémoire des intentions

Lorsqu'on travaille uniquement par prompts successifs, les intentions initiales restent dispersées dans les conversations avec l'agent.

Lorsque la session se termine, une partie de cette connaissance disparaît.

Le problème est que les prompts constituent en réalité une partie essentielle de la valeur apportée au logiciel : ils contiennent les décisions et les intentions du concepteur.

2. Les régressions fonctionnelles

Une nouvelle fonctionnalité peut casser une fonctionnalité précédente.

Exemple :

- On demande à l'IA de créer un système de gestion des utilisateurs.
    
- On lui demande ensuite d'ajouter une fonctionnalité de gestion des droits.
    
- L'agent modifie certains éléments et dégrade involontairement le système initial.
    

On entre alors dans une succession de corrections et de nouvelles erreurs.

C'est ce que l'intervenant appelle les régressions silencieuses.

3. La redécouverte permanente du contexte

À chaque nouvelle session, l'agent doit redécouvrir le fonctionnement de l'application.

Il doit explorer :

- L'organisation du code.
    
- Les fonctionnalités existantes.
    
- Les dépendances.
    
- Les règles métier.
    
- Les interactions entre les composants.
    

Cet effort est répété à chaque session.

Plus le projet grandit, plus cette exploration devient coûteuse et moins la compréhension de l'agent est fiable.

4. L'accumulation de code inutile

En demandant successivement des modifications à l'agent, on peut donner l'impression que le logiciel fonctionne correctement alors que le code sous-jacent devient progressivement incohérent.

L'agent peut conserver des éléments devenus inutiles, multiplier les implémentations et créer une architecture difficile à maintenir.

Le résultat visible peut être satisfaisant alors que la qualité réelle du logiciel se dégrade.

### Conclusion sur le Vibe Coding

Le Vibe Coding est excellent pour :

- Les prototypes.
    
- Les démonstrateurs.
    
- Les expérimentations.
    
- Les applications simples et temporaires.
    

Mais il devient risqué lorsqu'on veut construire un véritable produit logiciel, évolutif, maintenable et destiné à être utilisé durablement.