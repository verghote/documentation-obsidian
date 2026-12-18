
La **loi Godfrain** est la loi n° 88-19 du **5 janvier 1988** relative à la fraude informatique (du nom du député Jacques Godfrain). C'est le texte fondateur du droit pénal informatique en France : il a créé les infractions spécifiques aux atteintes contre les systèmes informatiques, aujourd'hui codifiées et renforcées aux **articles 323-1 à 323-8 du Code pénal** (sous l'intitulé _Des atteintes aux systèmes de traitement automatisé de données_).

# 1 La notion clé : le STAD

La loi protège tout **Système de Traitement Automatisé de Données (STAD)**. La jurisprudence interprète cette notion très largement : un ordinateur, un serveur, une base de données, un réseau d'entreprise, un site web, un smartphone ou un automate connecté constitue un STAD.

# 2 Les principales infractions prévues par le Code pénal

| **Article**            | **Infraction**                               | **Ce qu'elle recouvre concrètement**                                                                                                                                               | **Peines maximales (hors circonstances aggravantes)**                                                                                                                            |
| ---------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Art. 323-1 (al. 1)** | **Accès ou maintien frauduleux**             | Entrer sans autorisation dans un système (ex. exploitation d'une injection SQL, brute-force, utilisation d'un mot de passe volé) ou y rester après y être entré par erreur.        | **3 ans** d'emprisonnement et **100 000 €** d'amende _(jusqu'à 5 ans et 150 000 € s'il en résulte une suppression/modification de données ou une altération du fonctionnement)_. |
| **Art. 323-2**         | **Entrave au fonctionnement**                | Bloquer, ralentir ou fausser le fonctionnement normal d'un système (ex. attaque par déni de service DDoS, saturation serveur, sabotage logique).                                   | **5 ans** d'emprisonnement et **150 000 €** d'amende.                                                                                                                            |
| **Art. 323-3**         | **Atteinte aux données**                     | Introduire, supprimer, modifier (ex. exécuter un `UPDATE` non autorisé) ou extraire frauduleusement des données contenues dans un STAD.                                            | **5 ans** d'emprisonnement et **150 000 €** d'amende.                                                                                                                            |
| **Art. 323-3-1**       | **Détention / diffusion d'outils d'attaque** | Importer, détenir, offrir, céder ou mettre à disposition sans motif légitime un programme ou matériel conçu pour commettre les infractions ci-dessus (ex. malware, kit d'exploit). | Mêmes peines que l'infraction préparée ou facilitée.                                                                                                                             |
| **Art. 323-4**         | **Participation à un groupement**            | S'associer ou s'entendre pour préparer une ou plusieurs des infractions des articles 323-1 à 323-3-1.                                                                              | Alignées sur l'infraction préparée.                                                                                                                                              |

_(Note : lorsque ces faits visent un STAD mis en œuvre par l'État, les peines sont nettement aggravées — jusqu'à 7 à 10 ans d'emprisonnement et 300 000 € d'amende selon les cas, notamment en bande organisée.)_
# 3 Ce qu'il faut retenir en pratique

- **Le simple accès suffit :** même sans voler ni modifier de données, le seul fait de pénétrer sans droit dans une base ou un espace restreint (ou de s'y maintenir) est déjà punissable au titre de l'article 323-1.
    
- **L'intention frauduleuse est requise :** l'auteur doit agir en sachant qu'il n'a pas le droit d'accéder au système ou de modifier les données (ce qui exclut une simple erreur technique involontaire, mais pas un test d'intrusion effectué sans autorisation écrite du propriétaire).
    
- **La tentative est punissable (art. 323-7) :** essayer de forcer un accès ou d'injecter du code malveillant, même sans réussir, expose aux mêmes peines que l'infraction consommée.
    
- **L'absence de protection n'excuse pas l'intrusion :** la jurisprudence considère que le propriétaire d'un système n'a pas à prouver qu'il avait mis en place des verrous infranchissables pour que l'accès soit qualifié de frauduleux ; dès lors que l'accès n'est pas autorisé, l'infraction est constituée.