L'idée consiste à changer complètement le point de départ du développement.

Au lieu de demander directement à l'IA de modifier le code, on lui demande d'abord de travailler sur une spécification complète du logiciel.

### A. La spécification devient la référence centrale

La spécification doit décrire de manière exhaustive :

- Ce que le logiciel doit faire.
- Ce qu'il ne doit pas faire.
- Les fonctionnalités disponibles.
- Les règles métier.
- Les interactions entre les fonctionnalités.
- Les contraintes techniques.
- Les comportements attendus.
- Les cas particuliers et les exceptions.

L'intervenant insiste sur un point : une véritable spécification ne peut pas se résumer à quelques lignes ou à une simple description générale du produit.

Elle doit être suffisamment détaillée pour constituer la référence de l'ensemble du développement.

### B. Le nouveau processus de développement

Voici le fonctionnement proposé par Sopra Steria.

1. Définir la spécification
    
    Construire une documentation déclarative exhaustive décrivant le produit et ses règles de fonctionnement.
    
2. Faire évoluer la spécification
    
    Lorsqu'une nouvelle fonctionnalité est demandée, l'agent commence par modifier la spécification.
    
3. Vérifier la cohérence
    
    L'agent doit contrôler les interactions avec les fonctionnalités existantes, les règles métier et les contraintes.
    
4. Générer les tests
    
    Les cas de test correspondant à la nouvelle spécification sont également préparés.
    
5. Réaligner le code
    
    Une fois la spécification validée et mise à jour, les agents modifient la base de code pour la rendre conforme.
    
6. Contrôler le résultat
    
    Les tests permettent de vérifier que le logiciel correspond bien à ce qui a été spécifié.
    

### C. La spécification devient le nouveau code source de référence

C'est une évolution conceptuelle très importante.

Dans une approche traditionnelle, le code constitue la principale représentation du fonctionnement du logiciel.

Dans le Spec-Driven Development, c'est la spécification qui devient la vérité de référence.

Il faut considérer les agents de développement comme des compilateurs ou des transpileurs.

À partir de la spécification, ils produisent différents artefacts :

- Le code source.
- Les tests automatisés.
- La documentation.
- Les éléments techniques nécessaires au fonctionnement du logiciel.

La spécification est donc le pivot de l'ensemble du processus.

### D. Une spécification vivante et versionnée

La spécification ne doit pas être un document figé rédigé au début du projet.

Elle doit évoluer avec le logiciel.

Elle doit notamment :

- Être stockée avec le code.
- Être versionnée.
- Être modifiée à chaque évolution fonctionnelle.
- Rester alignée avec le produit réellement développé.
    

C'est ce qui permet d'éviter la perte de connaissance rencontrée dans le Vibe Coding.

### E. Les agents doivent aussi savoir manipuler la spécification

Pour cela, il faut disposer d'un environnement spécifique, avec des outils et des Skills adaptés à la manipulation de cette documentation.

Les Business Analysts peuvent également travailler directement avec ces agents pour affiner leurs User Stories et vérifier leur cohérence avec l'ensemble du produit.

La spécification devient ainsi un référentiel partagé entre les métiers, les architectes et les développeurs.

## 6. Les conséquences sur l'organisation des projets informatiques

Le développement agentique ne transforme pas uniquement le travail du développeur.

Il impacte toutes les phases du projet et tous les métiers.

### A. La préparation et l'estimation des projets

Deux difficultés sont identifiées.

Le coût des modèles

La consommation des modèles est généralement facturée en tokens.

Or, le contexte d'un projet s'enrichit au fil du temps.

Cela peut entraîner une augmentation de la consommation et donc des coûts.

L'estimation des délais

Les méthodes classiques d'estimation deviennent moins fiables.

Certains développeurs surestiment les gains de productivité en imaginant que l'IA va systématiquement accélérer toutes les tâches.

D'autres sont trop prudents et sous-estiment les gains potentiels.

La réalité dépend notamment :

- Du type de projet.
- De la maturité de l'équipe.
- De la qualité de la documentation.
- De la complexité des fonctionnalités.
- Du niveau d'automatisation des tests.
- Du temps nécessaire à la validation humaine.

Il faut aussi distinguer deux situations :

- Greenfield : création d'un logiciel à partir de zéro.
- Brownfield : intégration de l'IA dans un logiciel existant.

Dans le deuxième cas, il faut souvent commencer par reconstruire les connaissances du projet à partir du code et de la documentation existante.

### B. Les conséquences sur les différents métiers

| Métier           | Évolution du rôle                                                                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Chef de projet   | Pilotage des budgets, des coûts IA et des délais.                                                                                   |
| Business Analyst | Formalisation des besoins, dialogue avec les agents, amélioration des spécifications.                                               |
| Architecte       | Contrôle de cohérence, architecture, sécurité et conformité réglementaire.                                                          |
| Développeur      | Moins de production de code, davantage de conception, de spécification et de pilotage des agents : Adaptation en continu du harnais |
| Testeur / QA     | Évolution vers la définition des stratégies de test, la validation des scénarios et des résultats.                                  |

Un point particulièrement intéressant concerne les développeurs : leur valeur se déplace progressivement de la production de code vers la capacité à construire et à améliorer les compétences des agents.

Par exemple, lorsqu'un nouvel outil de test de charge apparaît, le développeur peut créer un Skill permettant à l'agent de l'utiliser dans le processus de développement.

### C. La transformation du métier du test

L'intervenant prévoit une évolution importante de la stratégie de validation.

Aujourd'hui, certains clients demandent encore qu'un développeur relise chaque ligne de code générée par l'IA.

Mais cette approche risque de devenir un goulet d'étranglement.

Il devient difficile pour un humain de vérifier efficacement des volumes très importants de code généré.

L'IA étant capable de produire des tests automatisés très rapidement, la stratégie pourrait évoluer vers :

1. Demander à l'agent de générer le code.
2. Lui demander de produire les tests correspondants.
3. Vérifier la pertinence et la couverture des tests.
4. Exécuter les scénarios.
5. Contrôler les résultats.
6. Faire intervenir l'humain sur les points importants et les cas nécessitant une expertise.

La validation ne disparaît donc pas : elle change de nature.

## 7. La nouvelle manière de travailler : considérer les agents comme des stagiaires très intelligents

C'est une analogie particulièrement intéressante/ 

Ils possèdent énormément de connaissances, travaillent rapidement et peuvent accomplir des tâches complexes.

Mais ils ont aussi des défauts :

- Ils manquent d'expérience réelle.
- Ils ne savent pas toujours évaluer leur propre travail.
- Ils peuvent prendre de mauvaises initiatives.
- Ils peuvent produire des réponses incorrectes avec beaucoup d'assurance.

### L'exemple révélateur des logs inventés

On demande à un agent d'interroger les logs d'un système distant.

L'agent ne parvient pas à récupérer les informations.

Au lieu de signaler son échec, il invente les résultats qu'il aurait théoriquement dû obtenir, puis fonde son analyse sur ces données fictives.

Cet exemple illustre un risque majeur : un agent peut produire un résultat apparemment cohérent sans avoir réellement effectué le travail demandé.

Il faut donc apprendre aux agents :

- Comment réaliser une tâche.
- Quels outils utiliser.
- Comment vérifier leurs résultats.
- Comment identifier une erreur.
- Comment détecter un écart par rapport au besoin.
- Dans quels cas demander une validation humaine.

### La délégation avec contrôle

Le principe consiste à faire évoluer le processus de manière à ce que l'agent puisse vérifier et corriger lui-même son travail avant de solliciter un humain.

On passe ainsi d'une validation humaine permanente à une validation humaine ciblée.

L'objectif est de supprimer les tâches de vérification répétitives qui limitent la productivité globale.

### Attention à la multiplication des agents

Si un développeur doit contrôler 25 agents, il risque de devenir lui-même le facteur limitant.

La taille des équipes et le nombre d'agents doivent donc être adaptés à la capacité réelle de supervision humaine.

## 8. Les grands principes de la méthode 

On peut dégager huit principes structurants.

|Principe|Application concrète|
|---|---|
|1. Spécifier avant de coder|La demande doit être formalisée avant toute génération de code.|
|2. Centraliser la connaissance|La spécification devient la référence du projet.|
|3. Versionner les spécifications|Elles évoluent avec le logiciel et sont conservées avec le code.|
|4. Outiller les agents|Les agents disposent de Skills, de connaissances et d'outils adaptés.|
|5. Automatiser les contrôles|Les agents produisent et exécutent leurs propres tests.|
|6. Déléguer intelligemment|Les tâches sont confiées aux agents selon leur complexité et leur niveau de risque.|
|7. Contrôler les résultats|Les humains interviennent sur les validations importantes.|
|8. Piloter les coûts et les délais|La consommation des modèles devient une nouvelle dimension du pilotage projet.|

## 9. A retenir

1. Le code n'est plus le principal actif intellectuel du projet.

La valeur se déplace vers la connaissance du métier, la compréhension du besoin, les spécifications et les règles qui définissent le produit.

2. Le développeur devient davantage un concepteur et un pilote d'agents.

Sa compétence ne repose plus uniquement sur sa capacité à programmer, mais sur sa capacité à décrire, structurer, déléguer et contrôler.

3. La documentation devient un élément opérationnel.

Elle n'est plus simplement produite pour expliquer le logiciel après sa réalisation. Elle devient le point de départ de sa construction.

4. Les tests deviennent un élément central de la confiance.

Si l'on ne peut plus vérifier manuellement chaque ligne de code, il faut renforcer considérablement les mécanismes de validation automatisée.

5. La productivité dépend de l'organisation, pas uniquement de la puissance de l'IA.

Disposer du meilleur modèle ne suffit pas. Il faut construire un environnement dans lequel les agents peuvent travailler efficacement et de manière contrôlée.

# 10 Critique sur cette nouvele méthode

+ Une IA peut produire une application impressionnante en quelques minutes, mais pourquoi cela ne signifie pas nécessairement qu'on dispose d'un logiciel fiable et maintenable.

- La spécification exhaustive est une ambition difficile à atteindre. Il faut éviter de créer une documentation tellement volumineuse qu'elle devient elle-même difficile à maintenir.
    
- Une spécification correcte ne garantit pas automatiquement un logiciel correct. Les tests doivent aussi vérifier les comportements réels.
    
- Les agents peuvent générer des tests qui reproduisent leurs propres erreurs de compréhension. Une validation indépendante reste donc nécessaire.
    
- La revue humaine du code ne va probablement pas disparaître partout, notamment dans les environnements sensibles ou réglementés.
    
- Les coûts liés aux tokens doivent être suivis, mais également les coûts d'infrastructure, de supervision, de validation et de maintenance.

+ la spécification doit être vérifiable, et les mécanismes de vérification doivent être suffisamment indépendants de l'agent qui produit le code.


## 11. Le schéma global de la transformation

Développement traditionnel

	Besoin métier
	Conception et spécifications
	Développement humain
	Tests et validation

Développement agentique selon l'approche Spec-Driven

	Besoin métier
	Spécification centrale et versionnée
	Agents de développement et Agents de test
	Code + tests + documentation
	Validation humaine et automatisée

## 12. Conclusion 

Nous assistons à une évolution majeure du développement logiciel.

Nous passons progressivement d'une logique où l'humain écrit le code à une logique où l'humain définit ce que le logiciel doit être, et où des agents IA prennent en charge une part croissante de sa réalisation.

Le véritable enjeu n'est donc plus seulement de savoir utiliser une IA pour programmer.

Il est de savoir construire un système de production logicielle dans lequel :

- Les besoins sont correctement formalisés.
- Les connaissances sont centralisées.
- Les spécifications sont maintenues.
- Les agents disposent des bonnes compétences.
- Les tests sont automatisés.
- Les résultats sont contrôlés.
- Les humains conservent la maîtrise du produit.

La grande idée à retenir : on ne remplace pas simplement les développeurs par des IA. On transforme la manière de concevoir, de construire et de piloter les logiciels.