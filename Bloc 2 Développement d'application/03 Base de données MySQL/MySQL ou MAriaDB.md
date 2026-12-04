
## 1. Introduction : Genèse et raison d'être de MariaDB

**MariaDB** est né en **2009** d'un embranchement (*fork*) du code source de **MySQL**. À cette époque, **Oracle Corporation** annonce le rachat de Sun Microsystems, alors propriétaire de MySQL.

Cette acquisition suscite une vive inquiétude au sein de la communauté open source : Oracle édite déjà sa propre base de données propriétaire haut de gamme (*Oracle Database*), concurrente directe de MySQL. Les développeurs craignent qu'Oracle ne bride l'évolution de MySQL, ne ferme certaines fonctionnalités derrière des licences payantes ou n'abandonne progressivement la version libre.

Pour garantir la pérennité d'un SGBD relationnel 100 % libre et communautaire, **Michael « Monty » Widenius** — le créateur historique de MySQL — lance alors **MariaDB** (nommé d'après sa fille cadet, Maria, tout comme MySQL portait le nom de sa fille aînée, My) et fonde la **MariaDB Foundation** pour protéger sa gouvernance ouverte.

## 2. Avantages de MariaDB par rapport à MySQL

* **Licence 100 % Open Source (GPL) sans bridage :** Contrairement à MySQL qui applique un double modèle (édition *Community* gratuite et édition *Enterprise* payante), MariaDB intègre toutes ses fonctionnalités avancées dans une seule édition libre.
* **Pool de threads (*Thread Pool*) natif et gratuit :** Indispensable pour absorber des milliers de connexions simultanées sans effondrement des performances. Cette fonctionnalité est incluse gratuitement dans MariaDB, alors qu'elle est réservée à l'édition *Enterprise* payante chez MySQL.
* **Richesse des moteurs de stockage :** En plus d'InnoDB, MariaDB embarque de nombreux moteurs spécialisés :
  * **Aria** (remplaçant sécurisé de MyISAM pour les tables internes/temporaires),
  * **ColumnStore** (stockage en colonnes pour l'analytique et le Big Data),
  * **Spider** (partitionnement distribué / *sharding*),
  * **CONNECT** (accès direct à des fichiers CSV, XML, JSON ou bases distantes via ODBC),
  * **S3** (archivage direct vers un stockage objet compatible S3).
* **Syntaxes et fonctionnalités SQL étendues :** Support de `CREATE OR REPLACE` sur davantage d'objets (procédures, fonctions, triggers, événements), tables versionnées dans le temps (*System-Versioned Tables*), séquences SQL (`CREATE SEQUENCE`), colonnes invisibles et mode de compatibilité **PL/SQL** (Oracle).
* **Haute disponibilité intégrée :** Intégration native de **Galera Cluster** pour la réplication multi-maître synchrone.
* **Adoption par défaut sous Linux :** MariaDB est le SGBD par défaut de la majorité des distributions Linux majeures (Debian, Ubuntu, Red Hat / RHEL, SUSE).

## 3. Inconvénients de MariaDB par rapport à MySQL

* **Fin de la compatibilité binaire stricte (remplacement *drop-in*) :** Si la migration de MySQL vers MariaDB reste généralement simple, le chemin inverse (MariaDB vers MySQL 8.x / 9.x) est désormais complexe. Les deux systèmes ont divergé sur leur dictionnaire de données, leurs fichiers internes et certaines syntaxes.
* **Stockage du type `JSON` moins optimisé :**
  * **MySQL** stocke les données `JSON` dans un format binaire optimisé permettant un accès rapide aux clés internes sans relire tout le document.
  * **MariaDB** traite `JSON` comme un alias de `LONGTEXT` avec une contrainte de validation syntaxique.
* **Absence de certaines fonctionnalités propres à MySQL :** MariaDB ne dispose pas du **MySQL Document Store** (API NoSQL via le protocole X), de **MySQL Shell (`mysqlsh`)**, ni de **MySQL Router**.
* **Écosystème cloud et outillage tiers :** MySQL bénéficie d'une adoption historique plus vaste et d'une offre d'hébergement managé plus répandue sur les grands fournisseurs cloud (ex. AWS RDS, Azure, Google Cloud), certains acteurs ayant même réduit leur offre managée MariaDB au profit de MySQL.
* **Incertitudes financières passées de l'entité commerciale :** Bien que le logiciel libre soit protégé par la *MariaDB Foundation*, la société commerciale *MariaDB plc* a traversé d'importantes turbulences financières (chute en bourse après son introduction via SPAC, restructurations, rachat par le fonds K1), ce qui a pu freiner certains décideurs grands comptes.

## 4. Tableau comparatif synthétique

| Critère | MariaDB (ex. 11.x) | MySQL (ex. 8.x / 9.x) |
| :--- | :--- | :--- |
| **Gouvernance / Éditeur** | MariaDB Foundation (à but non lucratif) & MariaDB plc | Oracle Corporation |
| **Licence** | 100 % GPL v2 (toutes fonctions incluses) | Double licence : GPL (Community) + Commerciale (Enterprise) |
| **Thread Pool** | Inclus gratuitement | Réservé à l'édition Enterprise (payante) |
| **Format `JSON`** | Stocké en texte (`LONGTEXT` + validation) | Format binaire optimisé |
| **Clause `CREATE OR REPLACE`** | Vues, procédures, fonctions, triggers, événements | Vues uniquement (`CREATE OR REPLACE VIEW`) |
| **Moteurs de stockage** | InnoDB, Aria, ColumnStore, Spider, CONNECT, S3, MyRocks… | InnoDB, MyISAM, Memory, CSV, Archive, Federated… |
| **Clustering multi-maître** | Galera Cluster (natif) | MySQL InnoDB Cluster / Group Replication |
| **Compatibilité Oracle (PL/SQL)** | Oui (mode Oracle intégré) | Non |
| **Outils d'administration CLI** | `mariadb`, `mariadb-dump`, `mariadb-admin` | `mysql`, `mysqldump`, `mysqladmin`, `mysqlsh` |

## 5. Quand choisir l'un ou l'autre ?

* **Choisir MariaDB** si vous privilégiez le logiciel 100 % libre sans risque de verrouillage éditeur (*vendor lock-in*), si vous avez besoin d'un *thread pool* gratuit pour de fortes montées en charge, de moteurs spécialisés (analytique avec ColumnStore, archivage S3) ou d'une intégration standard sous Linux.
* **Choisir MySQL** si votre application exploite intensivement des documents `JSON` complexes, si un progiciel tiers certifie exclusivement MySQL, ou si vous utilisez l'écosystème officiel Oracle (MySQL Document Store, MySQL Router, offres managées cloud standards).