## 1. À quoi sert `favicon.ico` ?

- C'est l'icône d'onglet (ou _favicon_) affichée à côté du titre de la page dans le navigateur, dans les favoris, l'historique ou certains raccourcis.
    
- Un fichier `.ico` peut contenir plusieurs résolutions (par exemple `16x16` et `32x32` pixels) afin de rester lisible selon l'échelle d'affichage.
    
- S'il est absent ou bloque sur une erreur `404`, le navigateur affiche une icône par défaut ou vide, et enregistre une erreur réseau (`GET /favicon.ico 404`) dans la console ou l'onglet réseau des outils développeur.
    

## 2. Où le placer et comment le déclarer ?

- **Emplacement :** à la racine publique du site (ex. `/favicon.ico` sur le serveur web, ou dans le dossier public du projet), en veillant à l'orthographe exacte **`favicon.ico`**.
    
- **Dans le HTML (`<head>`) :**
    
    1. Vérifier qu'il n'y a pas `<link rel="icon" href="data:,">` qui neutraliserait l'icône.
        
    2. Ajouter ou vérifier la déclaration dans `<head>` :
        
        HTML
        
        ```html
        <link rel="icon" href="/favicon.ico" sizes="any">
        ```
        
        _(Utiliser un chemin relatif comme `favicon.ico` ou le chemin du sous-dossier si le site n'est pas à la racine du domaine.)_
        

## 3. Comment s'assurer de son chargement ?

1. Ouvrir directement l'URL du fichier dans le navigateur (ex. `[https://exemple.fr/favicon.ico](https://exemple.fr/favicon.ico)`) pour vérifier qu'il répond avec un statut HTTP `200` et affiche l'image.
    
2. Ouvrir les outils développeur (`F12` ou clic droit -> **Inspecter**), aller dans l'onglet **Réseau** (**Network**), recharger la page et filtrer sur `favicon.ico` pour vérifier que la requête aboutit sans `404` ni erreur de chargement.
    
3. Forcer l'actualisation du cache navigateur (`Ctrl+F5` / `Ctrl+Shift+R` ou `Cmd+Shift+R`, ou tester en navigation privée) car le cache des favicons est souvent persistant.
    

## 4. Comment éviter un message d'erreur dans la console quand il n'est pas présent ?

- **Solution avec un vrai fichier :** placer un fichier `favicon.ico` valide à l'emplacement attendu (ou ajuster le `href` de `<link rel="icon" ...>` vers l'emplacement réel de l'icône) afin que la requête ne retourne plus `404`.
    
- **Solution temporaire sans fichier (désactiver la requête) :** ajouter `<link rel="icon" href="data:,">` dans le `<head>` indique au navigateur d'utiliser une donnée vide en mémoire plutôt que de demander `/favicon.ico`, ce qui évite l'erreur `404` en console (au prix de n'afficher aucune icône).