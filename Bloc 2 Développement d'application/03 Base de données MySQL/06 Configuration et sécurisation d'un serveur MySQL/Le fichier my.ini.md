Le fichier **`my.ini`** est le **fichier de configuration principal** de MySQL sous Windows. Il est lu au démarrage du serveur MySQL et de ses outils en ligne de commande afin de définir :

- **Où se trouvent les données et les journaux :** emplacement des bases (`datadir`), des binaires (`basedir`), des fichiers de langues (`lc_messages_dir`) et des logs (`log_error`, etc.).
    
- **Comment le serveur communique :** port réseau (`port=3306`), règles TLS (`tls_version`), activation ou non du plugin X (`mysqlx`).
    
- **Comment la mémoire et les moteurs de stockage fonctionnent :** taille des caches et tampons (`key_buffer_size`, `innodb_buffer_pool_size`, tampons de tri/lecture), moteur par défaut (`default_storage_engine`), encodage (`utf8mb4`) et règles SQL (`sql_mode`).
    
- **Comment les clients et utilitaires se comportent :** options par défaut pour `mysql.exe`, `mysqldump.exe` ou les outils de vérification d'index.
    

Dans **WampServer**, ce fichier centralise la configuration de l'instance MySQL gérée par l'environnement (notamment via la section `[wampmysqld64]`), et **tout changement enregistré dans `my.ini` nécessite un redémarrage du service MySQL / des services WampServer** pour être appliqué.

## 1. Structure générale et syntaxe du fichier `.ini`

- **Commentaires :** toute ligne commençant par `;` ou `#` est ignorée par MySQL. Pour activer une option commentée, retirez simplement le `;` en début de ligne.
    
- **Sections (`[nom_de_section]`) :** chaque section regroupe des options destinées à un programme ou un service précis. Le serveur lit la section commune (`[mysqld]`) ainsi que la section portant le nom exact du service Windows (ici `[wampmysqld64]`).
    
- **Options sans valeur :** une ligne seule comme `skip_federated`, `quick` ou `no_auto_rehash` équivaut à activer l'option booléenne correspondante.
    
- **Chemins sous Windows :** l'utilisation de `/` (`"c:/wamp64/..."`) est recommandée et évite les problèmes d'échappement liés à `\`.
    

Points de vigilance repérés dans votre fichier exemple

## 2. Documentation détaillée par section

### A. Section `[client]` — Options communes aux clients MySQL

Appliquée aux programmes clients (comme `mysql.exe` ou `mysqldump.exe`) lorsqu'ils se connectent au serveur :

- `port=3306` : port TCP par défaut utilisé par les clients pour joindre le serveur MySQL.
    
- `socket=/tmp/mysql.sock` : chemin de socket Unix/Linux (hérité d'un modèle multi-OS).
    

### B. Section `[wampmysqld64]` — Service MySQL de WampServer

#### 1. Accès, sécurité et modes d'exécution

- `;skip_grant_tables` _(commenté)_ : démarre le serveur sans contrôle des privilèges ni des mots de passe. À n'utiliser qu'en dernier recours pour réinitialiser un mot de passe administrateur, jamais en usage normal.
    
- `;shared_memory=on` _(commenté)_ : autorise la communication locale par mémoire partagée sous Windows.
    
- `port=3306` : port d'écoute TCP du serveur MySQL.
    
- `socket=/tmp/mysql.sock` : sans objet sous Windows.
    
- `mysqlx=0` : désactive le plugin **X Plugin** (protocole X / DevAPI sur port 33060), inutile si vous utilisez uniquement le protocole SQL standard.
    
- `require_secure_transport=off` : n'exige pas systématiquement une connexion chiffrée TLS pour toutes les sessions clientes.
    
- `tls_version=TLSv1.2,TLSv1.3` : restreint les versions TLS autorisées aux protocoles modernes TLS 1.2 et TLS 1.3.
    
- `secure_file_priv="c:/wamp64/tmp"` : limite les opérations `LOAD DATA` et `SELECT ... INTO OUTFILE / DUMPFILE` au dossier `c:/wamp64/tmp`, réduisant le risque d'accès arbitraire au système de fichiers.
    
- `explicit_defaults_for_timestamp=true` : impose un comportement standard et explicite pour les colonnes `TIMESTAMP` (gestion des valeurs `NULL` et des valeurs par défaut).
    
- `sql_mode=""` _(et `;sql_mode="STRICT_ALL_TABLES..."` commenté)_ : définit les règles de validation SQL. Avec `""`, MySQL est permissif (il peut tronquer ou convertir certaines valeurs avec un simple avertissement plutôt que de bloquer l'écriture). Activer un `sql_mode` strict renforce l'intégrité des données.
    
- `skip_federated` : désactive le moteur `FEDERATED` (accès à des tables distantes), souvent désactivé par sécurité et simplicité.
    

#### 2. Chemins, journaux et localisation

- `basedir="c:/wamp64/bin/mysql/mysql9.7.4"` : dossier d'installation des binaires et ressources de cette version de MySQL.
    
- `datadir="c:/wamp64/bin/mysql/mysql9.7.4/data"` : répertoire contenant les bases de données et fichiers internes.
    
- `log_error="c:/wamp64/logs/mysql.log"` : chemin du journal d'erreurs du serveur.
    
- `log_error_verbosity=2` : niveau de détail du log d'erreurs (`1` = erreurs, `2` = erreurs et avertissements, `3` = erreurs, avertissements et notes).
    
- `lc_messages_dir="c:/wamp64/bin/mysql/mysql9.7.4/share"` : emplacement des fichiers de messages traduits.
    
- `lc_messages=fr_FR` : langue d'affichage des messages d'erreur/système du serveur.
    

#### 3. Moteur par défaut, encodage et mémoires globales / par session

- `default_storage_engine=MYISAM` _(et `;default_storage_engine=InnoDB` commenté)_ : moteur utilisé par défaut lors d'un `CREATE TABLE` sans clause `ENGINE`. `MyISAM` ne gère ni les transactions ni les clés étrangères ; `InnoDB` est généralement préférable pour la fiabilité des données.
    
- `character_set_server=utf8mb4` : jeu de caractères par défaut du serveur (support complet de l'UTF-8, y compris caractères sur 4 octets).
    
- `collation_server=utf8mb4_unicode_ci` : règle de tri/comparaison insensible à la casse associée à `utf8mb4`.
    
- `key_buffer_size=256M` : mémoire globale dédiée aux index des tables `MyISAM`.
    
- `max_allowed_packet=64M` : taille maximale d'un paquet ou d'une requête/ligne transitant entre client et serveur.
    
- `table_definition_cache=600` : nombre de définitions de tables conservées en cache mémoire.
    
- `sort_buffer_size=2M` : tampon alloué par opération de tri (`ORDER BY`, `GROUP BY`).
    
- `net_buffer_length=8K` : taille initiale du tampon réseau de communication.
    
- `read_buffer_size=2M` : tampon alloué par session pour les lectures séquentielles.
    
- `read_rnd_buffer_size=2M` : tampon alloué par session pour les lectures après tri.
    
- `myisam_sort_buffer_size=64M` : mémoire utilisée lors du tri/création/réparation d'index `MyISAM`.
    

#### 4. Réplication et journalisation binaire

- `skip_log_bin` : désactive le journal binaire (_binary log_), qui enregistre les modifications de données et de structure (utile pour la sauvegarde à un instant précis et la réplication).
    
- `;log_bin="c:/wamp64/logs/mysql-bin"` _(commenté)_ : chemin/préfixe des fichiers de journal binaire si activé.
    
- `;binlog_format=mixed` _(commenté)_ : format d'écriture du journal binaire (le format `ROW` est souvent privilégié pour la précision des modifications ligne par ligne).
    
- `server_id=1` : identifiant unique du serveur dans une topologie de réplication.
    
- `skip_replica_start` : empêche le démarrage automatique du thread de réplication au lancement du serveur lorsqu'il n'est pas configuré en réplique.
    

#### 5. Paramètres du moteur InnoDB

Ces directives règlent le comportement de `InnoDB` (même si le moteur par défaut est `MyISAM`, `InnoDB` reste utilisé pour les tables système et toute table créée avec `ENGINE=InnoDB`) :

|**Directive**|**Rôle principal**|
|---|---|
|`innodb_buffer_pool_size=256M`|Taille du cache mémoire principal d'`InnoDB` (données et index).|
|`innodb_buffer_pool_instances=2`|Nombre de segments du buffer pool (utile surtout sur des pools volumineux).|
|`innodb_buffer_pool_dump_now=off` / `dump_at_shutdown=off` / `load_at_startup=off`|Désactive la sauvegarde et le rechargement automatique de l'état du buffer pool à l'arrêt/démarrage.|
|`innodb_data_file_path=ibdata1:12M:autoextend:max:500M`|Définit le fichier système `ibdata1` (taille initiale 12 Mo, extension automatique plafonnée à 500 Mo).|
|`innodb_default_row_format=dynamic`|Format de ligne par défaut (`DYNAMIC`), adapté aux colonnes volumineuses (`VARCHAR`/`BLOB`/`TEXT`).|
|`innodb_doublewrite=on` _(et `;skip_innodb_doublewrite`)_|Active la zone _doublewrite_ protégeant contre les écritures partielles de pages en cas de coupure électrique.|
|`innodb_file_per_table=1`|Stocke chaque table `InnoDB` dans son propre fichier `.ibd` plutôt que tout dans `ibdata1`.|
|`innodb_flush_log_at_trx_commit=1`|Écrit et synchronise le journal de transactions (_redo log_) sur disque à chaque validation (`COMMIT`) pour une durabilité maximale.|
|`innodb_flush_method=normal`|Méthode d'écriture/synchronisation des fichiers utilisée par `InnoDB`.|
|`;innodb_force_recovery=1` _(commenté)_|Mode de récupération d'urgence en cas de corruption `InnoDB` (à n'activer que pour extraire des données).|
|`innodb_ft_enable_stopword=off` / `min_token_size=0` / `max_token_size=10` / `optimize_fulltext_only=1`|Réglages des index _full-text_ `InnoDB` (mots vides, longueur des jetons et optimisation).|
|`innodb_io_capacity=2000`|Estimation du débit d'E/S disponible (IOPS) pour les tâches d'arrière-plan d'`InnoDB`.|
|`innodb_max_dirty_pages_pct=90` puis `80`|Seuil cible de pages modifiées non encore écrites sur disque (la valeur `80` finale l'emporte).|
|`innodb_lock_wait_timeout=600`|Durée maximale (en secondes) d'attente d'un verrou de ligne avant expiration.|
|`innodb_log_buffer_size=16M`|Taille du tampon mémoire pour le _redo log_ avant écriture sur disque.|
|`innodb_redo_log_capacity=512M`|Capacité totale allouée aux fichiers de _redo log_ `InnoDB`.|
|`innodb_page_size=16K`|Taille des pages `InnoDB` (fixée à l'initialisation du répertoire de données).|
|`innodb_purge_threads=10` / `read_io_threads=10` / `write_io_threads=4`|Nombre de threads dédiés à la purge des anciennes versions, à la lecture et à l'écriture E/S.|
|`innodb_stats_on_metadata=0`|Évite de recalculer les statistiques d'index lors de requêtes de métadonnées (améliore la réactivité).|
|`innodb_strict_mode=on`|Signale une erreur au lieu d'un avertissement en cas d'options invalides lors de la création/modification de tables `InnoDB`.|
|`innodb_thread_concurrency=16`|Limite indicative du nombre de threads concurrents côté `InnoDB` (`0` signifie sans limite).|
|`innodb_undo_log_truncate=on`|Permet de réduire automatiquement la taille des espaces d'_undo log_ lorsqu'ils deviennent trop volumineux.|

### C. Sections des utilitaires et du serveur générique

- **`[mysqldump]` :** `quick` force la lecture ligne par ligne (évite de charger toute la table en RAM lors d'un dump) et `max_allowed_packet=64M` fixe la taille max de paquet pour l'export.
    
- **`[mysql]` :** `no_auto_rehash` accélère le démarrage du client en ligne de commande en évitant de charger la complétion automatique des noms de tables/colonnes ; `;safe_updates` (commenté) permettrait de bloquer les `UPDATE` et `DELETE` sans clause `WHERE` sur clé.
    
- **`[isamchk]` et `[myisamchk]` :** paramètres de mémoire (`key_buffer_size`, `sort_buffer_size`, `read_buffer_size`, `write_buffer_size`) utilisés par les outils en ligne de commande de vérification/réparation d'index (à lancer serveur arrêté).
    
- **`[mysqlhotcopy]` :** `interactive_timeout` définit le délai d'inactivité avant fermeture de session pour cet ancien script utilitaire.
    
- **`[mysqld]` :** `port=3306` s'applique au serveur générique lorsqu'il est lancé sans nom de service spécifique.