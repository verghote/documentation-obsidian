## Description

Bash (Bourne Again SHell) est un interpréteur de commandes pour les systèmes Unix/Linux. Il permet à l’utilisateur de communiquer avec le système d’exploitation en tapant des commandes textuelles. Développé en 1989 par Brian Fox, c’est un successeur de l’interpréteur Bourne Shell (`sh`), créé dans les années 1970, mais plus puissant et flexible.

Bash permet de :

- Naviguer dans le système de fichiers : créer, déplacer, copier, supprimer des fichiers et dossiers ;
- Automatiser des tâches : écrire des scripts pour exécuter des actions répétitives ou complexes ;
- Gérer des processus et services : lancer, arrêter, surveiller des programmes ;
- Interagir avec d’autres programmes : combiner des outils pour traiter des données (texte, fichiers, réseau…).

## Exemples d’application

Pour naviguer efficacement dans un système depuis Bash, il est nécessaire de connaître les commandes de base qui le composent. On distingue deux sortes de commandes :

- **Les commandes internes** : Le code de la commande est implémenté au sein de l’interpréteur de commandes. Parmi elles, on trouve `pwd`, `cd` ou encore `echo` ;
- **Les commandes externes** : Le code de la commande se trouve dans un fichier binaire externe. Lors de l’appel de la commande, Bash va exécuter le binaire, ce qui réalisera l’action. On peut mentionner `cat`, `ls` ou `grep`.

L’ajout de nouvelles commandes se fait par "installation", qui consiste généralement à ajouter le fichier binaire de la commande dans le système, ainsi que les dépendances associées à cette dernière.

Voici notre liste des commandes à connaître pour maîtriser Bash et naviguer simplement dans un terminal Unix/Linux.

### Lister les fichiers présents dans un répertoire

- **Commande** : `ls` ;
- **Usage** : `ls <chemin_du_répertoire>` ;
- **Action sans arguments** : Liste les fichiers du répertoire courant (`./`).
- **Options utiles** :
    - `-l` : Affiche des détails sur les fichiers ;
    - `-a` : Affiche les fichiers cachés.

Exemples :

```bash
# liste les fichiers présents dans le répertoire /
$ ls /
etc tmp var home run boot sys mnt dev ...

# liste les fichiers présents dans le répertoire courant
$ ls
file1.txt file2.txt

# affiche le détail de tous les fichiers présents dans le répertoire courant
$ ls -la
total 164
drwxr-xr-x 1 user user   126 17 Sep 09:11 .
drwxr-xr-x 1 user user   336 16 Sep 14:41 ..
-rw-r--r-- 1 user user  1725 17 Sep 10:14 file1.txt
-rw-r--r-- 1 user user   202 17 Sep 13:17 file2.txt
```

### Lire le contenu d’un fichier

- **Commande** : `cat` ;
- **Usage** : `cat <chemin_du_fichier>` ;
- **Action sans arguments** : Affiche le contenu du _STDIN_.

Exemple :

```bash
# affiche le contenu du fichier '/etc/passwd'
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
...
```

### Changer le répertoire courant

- **Commande** : `cd` ;
- **Usage** : `cd <chemin_du_répertoire>` ;
- **Action sans arguments** : Déplace vers le répertoire de l’utilisateur.

Exemple :

```bash
# change le répertoire courant pour /etc
$ cd /etc
```

### Afficher le chemin absolu du répertoire courant

- **Commande** : `pwd` ;
- **Usage** : `pwd`.

Exemple :

```bash
# affiche le chemin absolu du répertoire courant
$ pwd
/home/user
```

### Créer un nouveau répertoire

- **Commande** : `mkdir` ;
- **Usage** : `mkdir <chemin_du_répertoire>` ;
- **Action sans arguments** : Erreur.

Exemple :

```bash
# crée le répertoire "new-directory" dans /home/user/
$ mkdir /home/user/new-directory
```

### Supprimer un fichier ou un répertoire

- **Commande** : `rm` ;
- **Usage** : `rm <chemin_du_fichier>` ;
- **Action sans arguments** : Erreur ;
- **Options utiles** :
    - `-r` : Supprime un répertoire ;
    - `-f` : Ignore les fichiers et arguments inexistants et ne demande jamais confirmation.

Exemples :

```bash
# supprime le fichier 'file1.txt'
$ rm file1.txt

# supprime le répertoire 'old-directory' dans /home/user/
$ rm -rf /home/user/old-directory
```

### Copier des fichiers ou des répertoires

- **Commande** : `cp` ;
- **Usage** : `cp <chemin_du_fichier_a_copier> <chemin_de_destination>` ;
- **Action sans arguments** : Erreur.
- **Options utiles** :
    - `-r` : Copie un répertoire.

Exemples :

```bash
# copie 'file1.txt' vers '/tmp/file1.txt'
$ cp file1.txt /tmp/

# copie le répertoire '/home/user/directory' vers '/tmp/new-directory'
$ cp -r /home/user/directory /tmp/new-directory
```

### Déplacer ou renommer des fichiers ou des dossiers

- **Commande** : `mv` ;
- **Usage** : `mv <chemin_de_l_element_a_deplacer> <chemin_de_destination>` ;
- **Action sans arguments** : Erreur.

Exemples :

```bash
# renomme le fichier 'file1.txt' en 'new-name.txt'
$ mv file1.txt new-name.txt

# déplace le dossier 'directory' présent dans le répertoire vers '/tmp/directory'
$ mv /home/user/directory /tmp/ 
```

### Afficher du texte ou des variables dans le terminal

- **Commande** : `echo` ;
- **Usage** : `echo <entree>` ;
- **Action sans arguments** : Affiche une ligne vide.
- **Options utiles** :
    - `-n` : N’ajoute pas de saut de ligne à la fin de l’affichage.

Exemples :

```bash
# affiche le message 'hello world' dans le terminal
$ echo hello world
hello-world

# affiche la valeur de la variable d'environnement 'PATH'
$ echo $PATH
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games
```

### Chercher des lignes correspondant à un motif dans un fichier

- **Commande** : `grep` ;
- **Usage** : `grep <search_pattern> <chemin_vers_le_fichier>` ;
- **Action sans arguments** : Erreur.
- **Options utiles** :
    - `-i` : Le motif fourni est insensible à la casse ;
    - `-r` : Recherche depuis un répertoire ;
    - `-v` : Recherche inversée (affiche toutes les lignes sauf celles qui contiennent le motif) ;
    - `-E` : Le motif est une expression régulière ;
    - `-n` : Affiche `n` lignes (avant et après) de contexte autour du résultat.

Exemples :

```bash
# cherche dans le fichier '/etc/passwd' les lignes qui contiennent exactement 'root'
$ grep root /etc/passwd
root:x:0:0:root:/root:/bin/bash

# cherche dans le fichier '/etc/passwd' les lignes qui contiennent le mot 'ROOT' peu importe la casse
$ grep -i 'ROOT' /etc/passwd
root:x:0:0:root:/root:/bin/bash

# cherche dans le dossier '/etc' si un fichier contient une ligne qui respecte la regex '[a-z]{4}:x:[0-9]:[0-9]:[a-z]{4}:/[a-z]+'
$ grep -Er '[a-z]{4}:x:[0-9]:[0-9]:[a-z]{4}:/[a-z]+' /etc
/etc/passwd:root:x:0:0:root:/root:/bin/bash
/etc/passwd:mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
/etc/passwd:news:x:9:9:news:/var/spool/news:/usr/sbin/nologin

# cherche toutes les lignes du fichier '/etc/passwd' qui ne contiennent pas la regex '[1-9]' (tous les chiffres compris entre 1 et 9)
$ grep -vE '[1-9]' /etc/passwd 
root:x:0:0:root:/root:/bin/bash
```

### Rechercher des fichiers et des répertoires

- **Commande** : `find` ;
- **Usage** : `find <chemin> <expression>` ;
- **Action sans arguments** : Liste tous les fichiers et répertoires à partir du répertoire courant.
- **Options utiles** :
    - `-name` : Cherche des fichiers par leur nom ;
    - `-iname` : Cherche des fichiers par leur nom peu importe la casse ;
    - `-type` : Cherche par type (`f` pour fichier, `d` pour répertoire) ;
    - `-exec` : Exécute une commande à chaque fois qu’un fichier est trouvé.

Exemples :

```bash
# cherche le fichier "file1.txt" dans le répertoire courant
$ find . -name file1.txt
./chemin/vers/file1.txt

# cherche tous les dossiers sous /home/user
$ find /home/user -type d
/home/user/Downloads
/home/user/Documents
...

# cherche depuis le répertoire courant tous les fichiers dont le nom contient la chaîne 'file'
# et réalise la commande 'ls -l' sur chacun d'entre eux
$ find -name '*file*' -exec ls -l {} \;
-rw-r--r-- 1 user user 18 Sep 17 14:49 ./file.txt
```

### Éditer un fichier en ligne de commande

- **Commande** : `nano` ;
- **Usage** : `nano <fichier>` ;
- **Action sans arguments** : Ouvre un éditeur vierge dans le terminal.

Exemple :

```bash
# ouvre ou crée le fichier 'notes.txt'
$ nano notes.txt
```

### Accéder au manuel d’une commande

- **Commande** : `man` ;
- **Usage** : `man <commande>` ;
- **Action sans arguments** : Erreur.
- **Options utiles** :
    - `-k` : Cherche des pages de manuel contenant un mot-clé.

Exemples :

```bash
# affiche le manuel de la commande 'ls'
$ man ls

# cherche les pages de manuel liées au mot-clé 'network'
$ man -k network
netstat (8) - Print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships
```

### Changer d’utilisateur

- **Commande** : `su` ;
- **Usage** : `su <nom_utilisateur>` ;
- **Action sans arguments** : Permet de devenir l’utilisateur `root`.
- **Options utiles** :
    - `-` ou `-l` : Lance un _shell de connexion_ de l’utilisateur cible (charge son environnement).

Exemples :

```bash
# bascule vers l'utilisateur 'user'
$ su user
Password: 
$ whoami
user

# bascule vers l'utilisateur 'root' en chargeant son environnement
$ su -
Password:
$ whoami
root
```

### Usages avancés en Bash

Une fois que les bases sont maîtrisées, Bash peut être utilisé pour automatiser des tâches complexes grâce à ses fonctionnalités de scripting.

#### Variables et substitution de commande :

Une variable Bash a la capacité de capturer le résultat d’une commande. Elles sont déclarées avec le symbole `$` lors de leur utilisation.

```bash
# affiche 'Hello world'
var='Hello world'
echo $var
```

Le `$()` exécute la commande qu’il contient et retourne la sortie de cette commande. Ce mécanisme permet de créer du contenu dynamique.

```bash
# crée un répertoire avec la date du jour
mkdir $(date +%Y-%m-%d)-backups

# affiche le nombre de fichiers dans le répertoire courant
$ echo "Le dossier $(pwd) contient les éléments :\n$(ls -l)"
Le dossier /home/user contient les éléments :
drwxr-xr-x 1 user user   6 Sep 16 21:29 Documents
-rwxrw-rw- 1 user user 288 Sep 16 21:32 file1.txt
```

#### Conditions et boucles :

Ces structures de contrôle permettent d’utiliser Bash comme langage de script pour automatiser des actions.

- `if` : L’instruction `if` exécute un bloc de code si une condition est vraie. Les conditions se trouvent entre crochets `[]` ou `[[]]`. On utilise des opérateurs spécifiques pour les comparaisons :
    - Numériques : `-eq` (égal), `-ne` (différent), `-gt` (plus grand que), `-lt` (plus petit que), etc.
    - Chaînes de caractères : `=` (égal), `!=` (différent).
    - Fichiers : `-f` (le chemin est un fichier), `-d` (le chemin est un répertoire).

```bash
# vérifie si le fichier existe
if [ -f "file1.txt" ]; then
    echo "Le fichier existe."
fi
```

- `for` : Pour répéter une action sur une liste d’éléments.

```bash
# itère sur tous les fichiers .txt dans le répertoire courant
for fichier in *.txt; do
  echo "Traitement de $fichier..."
done

# itère sur une plage de nombres
for i in {1..5}; do
    echo "Numéro $i"
done
```

- `while` : Pour répéter une action tant qu’une condition reste vraie.

```bash
# boucle while sur la variable count
count=1
while [ $count -le 3 ]; do
  echo "Tour $count"
  ((count++))
done
```

#### Redirection des flux et Pipes

Chaque commande en Bash a trois flux de données par défaut : l’entrée standard (`stdin`), la sortie standard (`stdout`) et la sortie d’erreur standard (`stderr`).

- Pipes (`|`) : Le pipe relie la sortie standard d’une commande à l’entrée standard de la suivante. Cela permet de créer des chaînes de commandes puissantes pour traiter des données à la volée.

```bash
# liste les fichiers et affiche uniquement ceux qui contiennent 'file' dans leurs noms
ls -l | grep "file"

# décode une chaîne encodée en Base64
echo -n 'SGVsbG8gd29ybGQK' | base64 -d
```

- Redirection (`>` et `>>`) : Au lieu d’afficher la sortie d’une commande sur le terminal, vous pouvez la rediriger vers un fichier.
- `>` : Écrase le contenu du fichier (ou le crée s’il n’existe pas).
- `>>` : Ajoute la sortie à la fin du fichier.
- `2>` : Le chiffre `2` représente le flux de sortie d’erreur (`stderr`). Vous pouvez donc séparer les erreurs des sorties normales.

```bash
# enregistre la liste des fichiers dans liste.txt
ls > liste.txt

# ajoute la date à la fin d'un journal
date >> journal.log

# redirige les erreurs de la commande 'find' vers le fichier '/dev/null'
find / -name "file1*" 2> /dev/null
```

#### Les guillemets

Les guillemets définissent la manière dont le shell interprète le contenu d’une chaîne. Les ignorer peut provoquer des erreurs inattendues, notamment avec les espaces dans les noms de fichiers.

- Guillemets doubles (`"`) : Autorisent les substitutions de variables (`$variable`) et de commandes (`$()`).

```bash
var="Hello"
echo "$var world"
# affiche : Hello world
```

- Guillemets simples (`'`) : Désactivent toutes les interprétations. Le contenu est traité littéralement.

```bash
var="Hello"
echo '$var world'
# affiche : $var world
```

- Backslash (`\`) : Échappe le caractère qui le suit immédiatement, le rendant littéral. On l’utilise pour cibler un caractère précis à ne pas interpréter.

```bash
echo "\$var world"
# affiche : $var world
```

## Références

- [https://www.w3schools.com/bash/index.php](https://www.w3schools.com/bash/index.php)
- [https://fr.linux-terminal.com/?p=1807](https://fr.linux-terminal.com/?p=1807)