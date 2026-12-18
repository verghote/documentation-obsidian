
### A. Les modèles de langage (LLM)

Un LLM est un modèle d'intelligence artificielle qui prédit la suite probable d'une séquence de texte.

Son fonctionnement repose sur quelques principes :

- Les textes sont transformés en unités appelées tokens.
- Ces tokens sont placés dans une fenêtre de contexte.
- Le modèle prédit le token suivant.
- Le processus se répète jusqu'à produire une réponse complète.

Deux notions sont particulièrement importantes :

- La fenêtre de contexte : elle possède une capacité limitée. Le modèle ne peut pas conserver indéfiniment toutes les informations d'un projet.
    
- La génération séquentielle : les tokens sont produits progressivement, ce qui explique une partie du temps nécessaire à la génération.
    

Cette limitation du contexte aura des conséquences importantes dans les projets logiciels de grande taille.

### B. Les agents IA

Un agent est un logiciel qui utilise un modèle de langage comme cerveau et qui dispose d'outils pour réaliser des tâches de manière autonome.

Par exemple, lorsqu'on demande à un agent de lire un fichier :

1. Il reçoit la tâche et la description de ses outils.
2. Il décide d'utiliser l'outil de lecture.
3. Il récupère le contenu du fichier.
4. Il réinjecte le résultat dans son contexte.
5. Il poursuit son raisonnement et fournit une réponse.

L'agent fonctionne donc selon une boucle : réflexion, utilisation d'outils, récupération des résultats et nouvelle réflexion.

### C. Le harnais (Harness)

Le harnais désigne l'environnement qui encadre et outille l'agent.

Il comprend notamment :

- Le modèle de langage utilisé.
- Les outils disponibles.
- Les mécanismes de mémoire.
- Les connaissances mises à disposition.
- Les règles de fonctionnement.
- Les compétences spécifiques (skills).

L'intervenant cite notamment Claude Code, GitHub Copilot et Antigravity comme exemples d'environnements de développement agentique.

### D. Les Skills

Un Skill est une compétence spécialisée que l'agent peut mobiliser lorsqu'il en a besoin.

On fournit à l'agent un savoir-faire structuré qu'il peut invoquer dynamiquement.

Exemples :

- Savoir produire des tests automatisés.
- Appliquer une architecture logicielle donnée.
- Respecter les règles de développement d'une entreprise.
- Réaliser des tests de performance.

À retenir : la performance d'un agent ne dépend pas uniquement de son modèle de langage. Elle dépend aussi de la qualité de son environnement, de ses outils et des connaissances qu'on lui fournit.


