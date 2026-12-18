
Sur **MySQL Server sous Windows**, la journalisation repose sur plusieurs fichiers et mécanismes gérés par le service `mysqld`. 
Leur configuration se fait principalement dans le fichier **`my.ini`** et leurs fichiers sont généralement stockés dans le répertoire `Data` de l'instance.

### 1. Emplacements standards sous Windows

Les chemins exacts varient selon la version et le mode d'installation (MySQL Installer, archive ZIP ou déploiement applicatif), mais on retrouve le plus souvent :

- **Fichier de configuration (`my.ini`) :**
    
    - `C:\ProgramData\MySQL\MySQL Server 9.7\my.ini` _(ou version correspondante)_
        
    - C:\wamp64\bin\mysql\mysql9.7.4\my.ini
        
- **Répertoire des données et logs par défaut :**
    
    - `C:\ProgramData\MySQL\MySQL Server 9.7\Data\`
    
    - C:\wamp64\bin\mysql\mysql9.7.4\data
    
    - Ou le chemin défini par la variable `datadir` dans `my.ini`.
        
- **Service Windows :**
    
    - Visible dans `services.msc` (`MySQL` ou wampapache64). Toute modification permanente dans `my.ini` nécessite un redémarrage du service.
        

### 2. Les principaux types de journaux (logs) MySQL

|**Type de journal**|**Variable principale**|**Utilité opérationnelle et sécurité**|**Impact disque / perf**|
|---|---|---|---|
|**Journal d'erreurs** (_Error Log_)|`log_error`|Démarrage/arrêt du service, erreurs critiques, refus de connexion, alertes de sécurité (`log_error_verbosity = 3`).|Faible|
|**Journal binaire** (_Binary Log_)|`log_bin`|Historique des modifications (`INSERT`, `UPDATE`, `DELETE`, `DDL`) ; indispensable pour la restauration à un instant T (_PITR_) et la réplication.|Modéré à élevé (selon volume d'écriture)|
|**Journal des requêtes lentes** (_Slow Query Log_)|`slow_query_log`|Requêtes dépassant `long_query_time` (et éventuellement sans index) pour diagnostiquer les goulots d'étranglement.|Faible à modéré|
|**Journal général** (_General Log_)|`general_log`|Chaque connexion client (avec IP/hôte et utilisateur) et chaque requête SQL reçue.|Très élevé (à utiliser ponctuellement)|

### 3. Configuration détaillée dans `my.ini`

Pour activer et encadrer ces journaux durablement, il faut modifier la section **`[mysqld]`** ([wampmysqld64] sous wampserver) du fichier `my.ini` (en mode qu'administrateur).


```ini
[wampmysqld64]
; ... (gardez vos autres paramètres existants inchangés)

; 1. Journal d'erreurs : déjà présent dans votre fichier, passez la verbosité à 3
log_error="c:/wamp64/logs/mysql.log"
log_error_verbosity=3

; 2. Journal binaire : désactivez skip_log_bin et activez log_bin en mode ROW
;skip_log_bin
log_bin="c:/wamp64/logs/mysql-bin"
binlog_format=ROW
binlog_expire_logs_seconds=2592000

; 3. Journal des requêtes lentes (optionnel, utile pour les performances)
slow_query_log=1
slow_query_log_file="c:/wamp64/logs/mysql-slow.log"
long_query_time=2

; 4. Journal général : laissé à 0 en continu (à activer ponctuellement à chaud)
general_log=0
general_log_file="c:/wamp64/logs/mysql-general.log"
log_output=FILE
```

_Note : sous Windows, utilisez des slashes `/` ou des doubles antislashs `\\` dans les chemins de `my.ini` pour éviter toute mauvaise interprétation des caractères d'échappement._

### 4. Procédure de mise en place et de contrôle

**1.Vérifier la configuration active avant modification :**

Ouvrez une invite de commandes ou votre client SQL en tant qu'administrateur et interrogez les variables de journalisation :

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'log_error', 'log_error_verbosity',
  'log_bin', 'binlog_format', 'binlog_expire_logs_seconds',
  'slow_query_log', 'slow_query_log_file',
  'general_log', 'general_log_file', 'log_output'
);
```

_Verification :_ La liste affiche l'emplacement actuel du `datadir`, l'état `ON`/`OFF` de chaque journal et les chemins des fichiers de logs.

**2.Mettre à jour my.ini et redémarrer le service MySQL :**

Réaliser une sauvegarde du fichier my.ini
Modifier les directives souhaitées sous [wampmysqld64] dans `my.ini`.
Enregistrer le fichier
Redémarrer le service MySQL 

**3.Confirmer la prise en compte des paramètres :**

Se reconnecter au serveur MySQL
Lancer la requête :

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'log_error', 'log_error_verbosity',
  'log_bin', 'binlog_format', 'binlog_expire_logs_seconds',
  'slow_query_log', 'slow_query_log_file',
  'general_log', 'general_log_file', 'log_output'
);
```

_Verification :_ Les valeurs retournées correspondent exactement à celles saisies dans `my.ini`.

**4.Activer et couper le General Log lors d'un diagnostic :**

Lorsqu'une analyse fine est nécessaire (par exemple pour suivre des connexions ou des requêtes suspectes), il faut activer le journal général à chaud puis le désactiver une fois l'investigation terminée :

```sql
SET GLOBAL general_log = 'ON';
-- Effectuer ou observer l'activité ciblée
SET GLOBAL general_log = 'OFF';
```

_Verification :_ Des lignes apparaissent dans le fichier `general_log_file` lorsque `general_log` est `ON`, et aucune nouvelle ligne n'est écrite après repassage à `OFF`.

### 5. Exploitation et maintenance des fichiers log sous Windows

- **Lecture du journal d'erreurs et du journal général :** ces fichiers sont des fichiers texte lisibles directement avec un éditeur texte 
    
- **Lecture du journal binaire (`binlog`) :** les fichiers `mysql-bin.000001`, `mysql-bin.000002`, etc. sont au format binaire. Pour les lire en clair depuis l'invite de commandes Windows  (C:\wamp64\bin\mysql\mysql9.7.4\bin) :
    
    ```dos
    mysqlbinlog.exe --base64-output=DECODE-ROWS -v "C:\wamp64\bin\mysql\mysql9.7.4\data\mysql-bin.000001"
    ```
    
- **Purge et rétention :** `binlog_expire_logs_seconds` purge automatiquement les anciens journaux binaires selon la durée choisie (ex. `2592000` secondes = 30 jours). Vous pouvez aussi purger manuellement un `binlog` devenu inutile après une sauvegarde complète :
    
    
    
    ```SQL
    PURGE BINARY LOGS BEFORE NOW() - INTERVAL 30 DAY;
    ```
    
- **Rotation des logs texte (`log_error`, `slow_query_log`, `general_log`) :** sur Windows, ces fichiers texte ne tournent pas tout seuls par taille ; surveillez régulièrement leur poids sur le disque et, si nécessaire, archivez-les ou utilisez `FLUSH LOGS;` après avoir déplacé/renommé l'ancien fichier afin que MySQL en ouvre un propre.