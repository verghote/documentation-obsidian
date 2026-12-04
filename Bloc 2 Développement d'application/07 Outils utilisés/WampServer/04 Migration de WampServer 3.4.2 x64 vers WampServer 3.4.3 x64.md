## 1. Présentation du contexte

Une nouvelle version de WampServer (3.4.3 – 64 bits) est disponible depuis le 20/11/2026.  
Elle apporte des mises à jour de plusieurs composants de l'environnement de développement :

- Apache 2.4.71
- PHP 8.0.30 à 8.6.0 (La version 8.5.13 remplace la version 8.5.12 dans laquelle une faille a été dévoilée le 19/11/2026 )
- MySQL 9.7.4
- MariaDB 11.4.14
- phpMyAdmin 5.2.3

Notre installation actuelle repose sur WampServer 3.4.2 (64 bits), avec notamment Apache 2.4.71, PHP 8.5.12, MySQL 9.5.0 et MariaDB 11.4.9 (version désactivée).

Deux méthodes peuvent être envisagées pour effectuer cette mise à jour.

## 2. Première méthode : mise à jour de WampServer et installation des Addons

Cette méthode consiste à conserver l'installation actuelle de WampServer et à procéder à une mise à jour cumulative du gestionnaire WampServer vers la version 3.4.3.

Les nouveaux composants (PHP, MySQL, MariaDB...) sont ensuite installés individuellement à l'aide des Addons proposés sur le site officiel.

### Déroulement des opérations

1. Réaliser une sauvegarde des bases de données MySQL et MariaDB.
2. Effectuer une sauvegarde de sécurité des fichiers de configuration.
3. Installer la mise à jour cumulative WampServer 3.4.3.
4. Télécharger et installer les Addons correspondant aux nouvelles versions de PHP, MySQL.
5. Activer les nouvelles versions des composants dans WampServer.
6. Restaurer les bases de données dans les nouvelles versions des SGBD.
7. Vérifier le fonctionnement des différents projets.

### Avantages

- Conservation de l'installation actuelle et de sa structure.
- Conservation des Virtual Hosts existants.
- Conservation du fichier Windows `hosts` et des configurations Apache associées.
- Absence de désinstallation et de réinstallation complète de WampServer.
- Risque limité de perturber la configuration générale du serveur.
- Possibilité de conserver temporairement les anciennes versions des composants pour faciliter une éventuelle marche arrière.

### Inconvénients

- Nécessité d'installer individuellement les différents Addons.
- Gestion de plusieurs versions de composants qui peuvent coexister dans l'installation.
- Nécessité de sauvegarder et de migrer les bases de données pour passer de MySQL 9.5.0 à MySQL 9.7.4.
- Conservation éventuelle de configurations anciennes ou de fichiers devenus inutiles.
- Nécessité de vérifier la compatibilité des anciennes configurations avec les nouveaux composants.

## 3. Deuxième méthode : désinstallation et réinstallation complète

Cette méthode consiste à supprimer entièrement l'installation actuelle de WampServer, puis à installer la nouvelle distribution WampServer 3.4.3.

Elle nécessite de sauvegarder au préalable les éléments indispensables à la conservation de notre environnement de développement.

### Déroulement des opérations

1. Sauvegarder toutes les bases de données MySQL et MariaDB.
2. Sauvegarder les fichiers de configuration des Virtual Hosts.
3. Sauvegarder le fichier Windows `hosts`.
4. Désinstaller complètement l'ancienne version de WampServer.
5. Installer WampServer 3.4.3 et ses prérequis.
6. Restaurer les bases de données.
7. Restaurer les fichiers de configuration des Virtual Hosts.
8. Vérifier le fonctionnement de l'ensemble de l'environnement.

### Avantages

- Installation entièrement neuve, reposant sur une distribution propre.
- Suppression des anciens composants et des éventuelles configurations devenues inutiles.
- Meilleure maîtrise des versions effectivement installées.
- Possibilité de repartir d'une configuration cohérente et documentée.
- Occasion de vérifier et de rationaliser les différents composants utilisés.

De plus on dispose de scripts Python automatisant la sauvegarde et la restauration des bases de données, et des virtual host y compris le fifchier Windows host

### Inconvénients

- Nécessité de sauvegarder et de restaurer les bases de données.
- Nécessité de sauvegarder puis de recréer les Virtual Hosts.
- Nécessité de sauvegarder et de restaurer le fichier Windows `hosts`.
- Temps d'intervention plus important.
- Risque d'erreur lors de la restauration des configurations et des bases de données.

## 4. Comparatif des deux méthodes

|Critères|Mise à jour + Addons|Réinstallation complète|
|---|---|---|
|Gestionnaire WampServer|Mis à jour|Réinstallé|
|Nouveaux composants|Installation par Addons|Inclus ou installés par Addons|
|Bases de données|Sauvegarde et migration|Sauvegarde et restauration|
|Virtual Hosts|Conservés|À restaurer|
|Fichier `hosts`|Conservé|À restaurer|
|Configurations personnalisées|Conservées en principe|À restaurer|
|Configuration Xdebug|À reconstituer|À reconstituer|
|Nettoyage de l'installation|Partiel|Complet|
|Temps d'intervention|Plus faible|Plus important|
|Risque lié à la migration|Plus limité|Plus important|

### Attention : configuration de Xdebug

Dans les deux méthodes, nous perdrons la configuration personnalisée de Xdebug actuellement présente dans le fichier `php.ini`.

Il faudra donc reconstituer cette configuration après l'installation des nouvelles versions de PHP.

Cette opération concerne notamment les directives permettant d'activer Xdebug, de configurer le débogage à distance ou de communiquer avec l'IDE PhpStorm.

Il faudra également vérifier que les paramètres sont correctement définis pour les versions de PHP utilisées en mode Apache et en mode FCGI.

## 5. Conclusion : choix de la méthode retenue

La mise à jour cumulative suivie de l'installation des Addons présente, à première vue, plusieurs avantages.  
Elle est plus simple, moins longue et surtout moins risquée puisqu'elle permet de conserver la configuration actuelle de WampServer, notamment les 17 Virtual Hosts et le fichier `hosts`.

Cependant, cette méthode maintient également une installation existante qui a pu accumuler au fil du temps différentes versions de composants et des configurations spécifiques.

Nous choisissons de privilégier la **désinstallation complète de WampServer 3.4.2, suivie de l'installation de WampServer 3.4.3**.

Même si cette solution nécessite davantage de précautions et de travail, elle présente l'intérêt de repartir sur une installation propre et maîtrisée.

Les sauvegardes préalables permettront de récupérer les bases de données, les Virtual Hosts et les configurations indispensables à notre environnement de développement.

Cette réinstallation sera également l'occasion de vérifier les versions des différents composants, de rétablir la configuration de Xdebug et de contrôler le bon fonctionnement de l'ensemble de nos projets.

## 6. Travaux préalables

### Configuration actuelle des services

Notre installation WampServer utilise actuellement deux services démarrés automatiquement :

- `wampapache64` : serveur Apache ;
- `wampmysqld64` : serveur MySQL.

Le service `wampmariadb64` est également installé, mais il n'est pas démarré automatiquement et nous n'utilisons actuellement aucune base de données MariaDB pour nos applications.

Nous ne prévoyons donc pas de sauvegarde ni de migration des bases MariaDB dans le cadre de cette opération.

La procédure de sauvegarde et de restauration concernera exclusivement MySQL.

### 6.1 Sauvegarde des bases de données MySQL

Exécuter le script **save_all_database.py**

### 6.2 sauvegarde des utilisateurs MySQL

Les utilisateurs MySQL sont définis au niveau du serveur et non dans chacune des bases applicatives.

Ils permettent notamment aux applications PHP de se connecter à MySQL avec des droits spécifiques.

**La désinstallation de WampServer entraînera la perte de l'ensemble des utilisateurs MySQL actuellement définis, ainsi que de leurs privilèges.**

En effet, les comptes utilisateurs et leurs droits sont stockés dans les bases système de MySQL. Or, ces bases ne sont volontairement pas sauvegardées avec notre procédure d'exportation des bases applicatives.

Il faudra donc impérativement recenser les utilisateurs existants avant la désinstallation.

Pour chaque utilisateur, nous devons conserver :

- son nom ;
- son hôte de connexion (`localhost`, `127.0.0.1` ou autre) ;
- ses droits d'accès ;
- les bases et tables auxquelles il peut accéder ;
- ses privilèges particuliers éventuels.

Pour cela, nous pouvons utiliser la commande :

```
SELECT user, host
FROM mysql.user
ORDER BY user, host;
```

Les privilèges associés à chaque compte peuvent être obtenus avec :

```
SHOW GRANTS FOR 'nom_utilisateur'@'localhost';
```

Il faudra exécuter cette commande pour chaque compte recensé, en adaptant le nom de l'utilisateur et son hôte.

Les résultats devront être conservés dans un fichier de sauvegarde indépendant.

#### Conséquences pour les applications

La réinstallation de MySQL entraînera également l'impossibilité pour les applications de se connecter avec leurs anciens identifiants tant que les comptes n'auront pas été recréés.

Il faudra donc :

1. **Recenser tous les utilisateurs MySQL actuellement utilisés par les applications.**
2. **Identifier les projets qui utilisent chacun de ces comptes.**
3. **Conserver les mots de passe correspondants de manière sécurisée.**
4. **Recréer les utilisateurs dans la nouvelle installation MySQL.**
5. **Leur réattribuer les privilèges nécessaires.**
6. **Vérifier les connexions depuis les applications PHP.**

**Attention :** les fichiers de configuration des applications contenant les identifiants MySQL ne seront pas modifiés par la désinstallation de WampServer, puisque nos projets sont stockés indépendamment sur le disque J:. Cependant, les comptes correspondants n'existeront plus sur le nouveau serveur. Il faudra donc les recréer avec les mêmes identifiants et mots de passe, dans la mesure du possible.

Cette opération est indispensable au bon fonctionnement des applications.

Pour automatiser cette tâche,  lancer le script python **save_user.py** permet de génèrer un fichier **save_user.sql** contenant les instructions de création des utilisateurs et de leur droits.

# 8. Installation de la nouvelle version

- arréter les services wampapache64 et wampmysqld64
- Désisnstaller Wampserver en exécutant le fichier C:\wamp64\unins000.exe
- vérifier la suppression du répertoire C:\wamp64 (le supprimer si ce n'est pas le cas)
- Insttaler la dernière version en exécutant le fichier fourni : **wampserver3.4.3_x64.exe**
- Lors de l'installation, choisir le navigateur chrome (C:\Program Files\Google\Chrome\Application\chrome.exe) comme navigateur par défaut à la place de Edge et choisir notepad++ (C:\Program Files\Notepad++\notepad++.exe) comme éditeur
- Lancer Services et placer les services wampapache64 et wampmysqld64 en démarrage automatique (bouton appliquer).
- Lancer WampServer à partir de l'icône sur le bureau. Le logo doit être vert dans la barre d'état
- Lancer sur le navigateur l'url 127.0.01 pour vérifier la configuration

```
Wampserver Version 3.4.3 - 64bit
 Apache 2.4 - MySQL 5, 8 & 9 - MariaDB 10 & 11 - PHP 5, 7 & 8
 ## Configuration Serveur

Version Apache : 2.4.71  
Server Software : Apache/2.4.71 (Win64) PHP/8.5.13 mod_fcgid/2.3.10-dev - Port défini pour Apache : 80

Version de PHP : [Apache module]  8.5.13 
[FCGI] 8.0.30 - 8.1.34 - 8.2.36 - 8.3.37 - 8.4.28 - 8.5.13 - 8.6.0 

Version de MySQL : 9.7.4 - Port défini pour MySQL : 3306 - SGBD par défaut 

Version de MariaDB : 11.4.14 - Port défini pour MariaDB : 3307 

## Outils

- [phpinfo()]
- [xdebug_info()]
- [PhpSysInfo 3.4.7]
- [Ajouter un Virtual Host]

## Vos Projets (0)

- Aucun projet.  
    Pour en ajouter un nouveau, créez simplement un répertoire dans 'www'.

## Vos Alias (2)

- [phpmyadmin 5.2.3](http://127.0.0.1/phpmyadmin5.2.3/)
- [adminer 6.3.0](http://127.0.0.1/adminer/)

## Vos VirtualHost (1)

- [localhost](http://localhost/)
```

## 9. Travaux post-installation

- **Exécuter le script restore_all_database.py**
- **Vérifer la présence des base de données sous PhpMyadmin**
- **Exécuter le script restore_virtual_host.py**

```
=================================================================
          RESTAURATION VIRTUALHOSTS WAMPSERVER
=================================================================
➜ Recherche des versions Apache installées...
✔ 1 version(s) Apache détectée(s).
➜ Une seule version Apache détectée.
✔ Version Apache sélectionnée automatiquement : apache2.4.71
➜ Configuration : C:\wamp64\bin\apache\apache2.4.71\conf\extra\httpd-vhosts.conf

-----------------------------------------------------------------
➜ Version Apache : apache2.4.71
⚠ Les fichiers suivants vont être remplacés :
  C:\wamp64\bin\apache\apache2.4.71\conf\extra\httpd-vhosts.conf
  C:\Windows\System32\drivers\etc\hosts
-----------------------------------------------------------------

Confirmez-vous la restauration ? (O/N) : o

➜ Début de la restauration...
✔ D:\Mes utilitaires\Apache  et Virtual host\backup_virtual_host\httpd-vhosts.conf → C:\wamp64\bin\apache\apache2.4.71\conf\extra\httpd-vhosts.conf
✔ D:\Mes utilitaires\Apache  et Virtual host\backup_virtual_host\hosts → C:\Windows\System32\drivers\etc\hosts

=================================================================
✔ RESTAURATION TERMINÉE AVEC SUCCÈS.
=================================================================

Appuyez sur Entrée pour quitter...
```

- **clic droit sur l'icône Wampserver > outil > redémarrage dns pour prendre en compte les modification**
- **Lancer le script restore_user.py pour récréer les utilisateurs**
- **Vérifier le fonctionnement de chaque application web**

Il est fort possible que lcertaines applications ne fonctionnent plus, il faudra dans ce cas redonner les droits en relançant dans les applications les commandes sql accordants les droits à l'utilisateur défini dans l'application. ces comandes se trouvent soit dans le script create_user.sql soit dans les scripts de création des tables

- **Restaurer la configuration Xdebug** : C:\wamp64\bin\php\php8.5.13\phpForApache.ini

```
zend_extension="c:/wamp64/bin/php/php8.5.13/zend_ext/php_xdebug-3.5.3-8.5-ts-vs17-x86_64.dll"
;xdebug.mode allowed are : off develop coverage debug gcstats profile trace
xdebug.output_dir="c:/wamp64/tmp"
xdebug.show_local_vars=0
xdebug.log="c:/wamp64/logs/xdebug.log"
;xdebug.log_level : 0 Criticals, 1 Connection, 3 Warnings, 5 Communication, 7 Information, 10 Debug	Breakpoint
xdebug.log_level=7
xdebug.profiler_output_name=trace.%H.%t.%p.cgrind
xdebug.use_compression=false
xdebug.mode=develop,debug
xdebug.start_with_request=yes
xdebug.client_host=127.0.0.1
xdebug.client_port=9003

```

Il faut remplacer la ligne xdebug.mode=develop par xdebug.mode=develop,debug et ajouter trois autres paramètres

- **Vérifier le fonctionnement de x_debug**