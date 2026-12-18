
Ce blocage agaçant dans Visual Studio est un grand classique du développement .NET. Il se produit généralement lorsque le processus de compilation (`MSBuild`) ou l'analyseur de code en arrière-plan (Roslyn) se retrouve **verrouillé en boucle infinie** ou tente d'écrire dans un fichier en cours d'utilisation par un processus orphelin (par exemple, une précédente instance de votre application GSB qui tourne toujours en arrière-plan et bloque ses propres fichiers binaires).

Voici comment résoudre ce problème à l'instant T, puis comment éviter qu'il ne se reproduise :

Vérifier préalablement que les dernières modifications ont bien été enregistrées, en ouvrant ces fichiers sous Notepad++. Si ce n'est pas le cas, copier le code ouvert dans Visual Studio et coller le dans l'onglet correspondant de Notepad++ et procéder à l'enregistrement (Ctrl s)
### 1. Débloquer la situation immédiatement (Sans redémarrer le PC)

Puisque Visual Studio refuse de se fermer et que l'IDE est gelé :

1. Ouvrez le **Gestionnaire des tâches** de Windows (`Ctrl + Shift + Esc`).
    
2. Dans l'onglet _Processus_, cherchez :
    
    - **Microsoft Visual Studio** (ou `devenv.exe`)
        
    - **MSBuild** (`MSBuild.exe`)
        
    - Les processus de votre application (le nom de votre exécutable).
        
3. Faites un clic droit sur ces processus et choisissez **Fin de tâche**.
    
4. Rouvrez Visual Studio. (Pensez à faire un _Nettoyer la solution_ avant de relancer une compilation).
    

### 2. Pourquoi cela se produit-il ? (Les causes fréquentes)

- **Une application zombie en arrière-plan :** Si vous avez lancé une session de test de votre application et qu'elle a planté ou s'est mal fermée, la connexion à la base de données ou le fichier exécutable reste ouvert. Lorsque Visual Studio essaie de recompiler, il n'arrive pas à écraser l'ancien fichier `.exe` ou les DLLs dans `bin/Debug/net10.0`, et le processus de génération s'éternise indéfiniment.
    
- **L'antivirus / Windows Defender :** Parfois, l'antivirus scanne les fichiers `.dll` ou `.exe` générés au moment exact où Visual Studio essaie de les modifier, ce qui provoque un verrouillage temporaire que MSBuild attend désespérément.
    
- **Le rechargement à chaud (Hot Reload) :** Les fonctionnalités de modification à chaud sur .NET 10 peuvent parfois se synchroniser difficilement avec des structures complexes ou des modifications de fichiers de configuration.
    

### 3. Les bonnes habitudes pour y remédier durablement

- **Toujours stopper le débogage proprement :** Évitez de fermer la fenêtre console de votre application avec la croix rouge `[X]` si vous pouvez utiliser le bouton **Arrêter le débogage** (le carré rouge) ou le raccourci `Maj + F5` dans Visual Studio.
    
- **Exclure le dossier du projet de l'analyse antivirus (si récurrent) :** Si le problème survient très souvent, ajouter une exception dans Windows Defender pour le dossier de vos projets de développement évite que l'antivirus ne bloque les fichiers durant la compilation.