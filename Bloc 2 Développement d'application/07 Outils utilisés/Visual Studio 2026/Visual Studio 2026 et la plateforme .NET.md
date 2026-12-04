# 1. Présentation de Visual Studio 2026

## 1.1. Qu'est-ce que Visual Studio ?

Visual Studio 2026 est un environnement de développement intégré, appelé IDE (Integrated Development Environment), édité par Microsoft.

Il permet de développer des applications dans différents langages, notamment C#, Visual Basic et C++.

![Presentazione dell'IDE di Visual Studio | Microsoft Learn](https://images.openai.com/static-rsc-4/xSHwEmbjHnQhBzNqmBh9E-_L3mfJK8z9D9XUmBYeo_1CJSIeZKkhPQHjYlvRgwx7gK4A2Xk7p-qznLM1Dk1Xofv7BfmUXA5HvYwh-DMpqUAyo_F4pMFFu-qa_E0Lw4vjzZ6B_GNY9JKvsFllMuqBKNd6rVq-FwnE0QDn6kD7eqM?purpose=inline)

[](https://learn.microsoft.com/it-it/visualstudio/ide/quickstart-ide-orientation?view=visualstudio)

Visual Studio regroupe plusieurs outils :

- Un éditeur de code pour écrire les programmes.
- Un gestionnaire de projets et de solutions.
- Un compilateur pour transformer le code source en programme exécutable.
- Un débogueur pour rechercher et corriger les erreurs.
- Des outils de tests.
- Des outils de gestion des bibliothèques et des dépendances.
- Des outils de publication des applications.

## 1.2. Solution et projet

Il est important de distinguer ces deux notions.

Une solution est un conteneur qui peut regrouper plusieurs projets participant à une même application.

Un projet définit une application ou une bibliothèque. Il contient les fichiers sources et un fichier de configuration portant l'extension `.csproj`.

Exemple :

```text
GestionEtudiant.sln
│
├── GestionEtudiant.Interface
│   ├── Program.cs
│   ├── Etudiant.cs
│   └── GestionEtudiant.csproj
│
├── GestionEtudiants.Metier
│   ├── Section.cs
│   └── GestionEtudiant.Metier.csproj
│
└── GestionEtudiants.Tests
    ├── EtudiantTest.cs
    └── GestionEtudiant.Tests.csproj
```

Une solution peut donc contenir plusieurs projets, éventuellement développés avec des frameworks différents.

## 1.3. Le fichier .csproj

Le fichier `.csproj` est un fichier de configuration XML qui décrit les caractéristiques d'un projet C#.

Exemple :

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

Voici la signification des principales propriétés :

|Propriété|Signification|
|---|---|
|`OutputType`|Type de sortie : application console (`Exe`) ou bibliothèque (`Library`).|
|`TargetFramework`|Version de .NET ciblée par le projet.|
|`ImplicitUsings`|Active les imports automatiques de certains espaces de noms.|
|`Nullable`|Active les annotations et les contrôles de références nullables.|

La propriété `TargetFramework` sera particulièrement importante dans la suite de cette documentation.

# 2. Comprendre les trois notions fondamentales

Il ne faut surtout pas confondre Visual Studio, le SDK .NET et le Runtime .NET.

Ces trois éléments ont des rôles différents et complémentaires.

# 2.1. Première notion : Visual Studio, l'IDE

Visual Studio est le logiciel dans lequel le développeur travaille.

Il permet de :

- Créer un projet.
- Écrire le code C#.
- Modifier les propriétés du projet.
- Lancer une compilation.
- Exécuter le programme.
- Déboguer l'application.

Visual Studio constitue donc l'environnement de travail du développeur.

Il ne faut pas le confondre avec .NET : Visual Studio utilise les outils .NET pour compiler et exécuter les applications.

# 2.2. Deuxième notion : le SDK .NET

SDK signifie Software Development Kit, c'est-à-dire kit de développement logiciel.

Le SDK fournit les outils nécessaires pour développer et compiler des applications .NET.

Il comprend notamment :

- Le compilateur C#.
- Le système de compilation MSBuild.
- Les commandes de gestion des projets.
- Les bibliothèques de référence permettant de compiler pour une version donnée de .NET.
- Le Runtime correspondant à la version du SDK.

Le SDK permet notamment d'utiliser les commandes suivantes :


``` powershell
dotnet new
dotnet build
dotnet run
dotnet publish
dotnet test
```

Par exemple, le SDK .NET 10 permet de créer et de compiler des projets ciblant .NET 10.

À retenir : pour développer une application C#, il faut disposer d'un SDK compatible avec le framework cible.

# 2.3. Troisième notion : le Runtime .NET

Le Runtime est l'environnement nécessaire à l'exécution d'une application .NET.

Il permet notamment :

- De charger les programmes compilés.
- D'exécuter le code.
- De gérer la mémoire.
- De gérer les exceptions.
- D'utiliser les bibliothèques de la plateforme.

Contrairement au SDK, le Runtime ne contient pas tous les outils nécessaires pour développer et compiler des applications.

Un utilisateur qui souhaite simplement exécuter une application peut donc se contenter du Runtime adapté, si l'application est publiée en mode dépendant du framework.

# 2.4. Schéma récapitulatif

Visual Studio 2026

L'environnement de développement

Édition du code, gestion des projets, débogage

Utilise les outils de développement

SDK .NET 10

Le kit de développement

Compilateur, MSBuild, outils et bibliothèques de référence

Produit une application compilée

Runtime .NET 10

L'environnement d'exécution

Permet de faire fonctionner l'application

Une précision importante : le Runtime n'est pas nécessairement fourni par le SDK pour chaque plateforme ou chaque type d'application. Des composants supplémentaires peuvent être nécessaires, par exemple pour les applications Windows Forms et WPF.

# 2.5. Exemple concret

Un projet possède la configuration suivante :

```xml
<TargetFramework>net10.0</TargetFramework>
```

Cela signifie que le projet cible .NET 10.

Pour le développer :

- Visual Studio doit être compatible avec le SDK utilisé.
- Le SDK .NET 10 doit être disponible.

Pour exécuter l'application compilée en mode classique :

- Le Runtime .NET 10 correspondant doit être installé sur l'ordinateur d'exécution.

Il est donc possible d'avoir Visual Studio sans disposer du SDK d'une version particulière, ou d'avoir un Runtime sans disposer du SDK correspondant.

# 3. Les différentes générations de frameworks .NET

# 3.1. .NET Framework : la génération historique

Première génération de la plateforme Microsoft .NET, apparue en 2002.

.NET Framework est historiquement destiné aux applications Windows.

Il a notamment été utilisé pour développer :

- Des applications Windows Forms.
- Des applications WPF.
- Des applications ASP.NET historiques.
- Des bibliothèques de classes.

Les versions courantes de cette génération sont notamment .NET Framework 4.8 et 4.8.1.

Exemple de déclaration dans un ancien projet :


```xml
<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>
```

Il ne faut pas confondre cette famille avec les versions modernes de .NET.

# 3.2. .NET Core : la génération multiplateforme


Nouvelle génération apparue en 2016, conçue pour être multiplateforme et open source.

.NET Core permet notamment de développer des applications destinées à Windows, Linux et macOS.

Les principales versions ont été :

- .NET Core 1.0
- .NET Core 2.0
- .NET Core 3.0
- .NET Core 3.1

À partir de .NET 5, Microsoft a abandonné le nom .NET Core pour revenir à l'appellation simplifiée .NET.

# 3.3. .NET moderne : depuis .NET 5


Plateforme actuelle de Microsoft, issue de l'évolution de .NET Core.

Les versions se succèdent désormais selon un rythme annuel.

|Version|Année de sortie|Type|
|---|---|---|
|.NET 5|2020|STS|
|.NET 6|2021|LTS|
|.NET 7|2022|STS|
|.NET 8|2023|LTS|
|.NET 9|2024|STS|
|.NET 10|2025|LTS|
|.NET 11|2026|STS|

LTS signifie Long Term Support : support à long terme.

STS signifie Standard Term Support : support standard.

Les versions LTS et STS sont toutes deux des versions officielles. Leur principale différence concerne la durée de support.

Au 27 novembre 2026 :

|Version|Type|Fin du support|
|---|---|---|
|.NET 10|LTS|14 novembre 2028|
|.NET 11|STS|14 novembre 2028|

.NET 8 et .NET 9 ont atteint leur fin de support le 10 novembre 2026.

# 4. Les versions de .NET : SDK, Runtime et Framework cible

Une erreur fréquente consiste à croire que l'installation d'une version du Runtime permet automatiquement de créer des projets avec cette version.

Ce n'est pas le cas.

# 4.1. Les différentes versions installables

Pour une même version de .NET, plusieurs composants peuvent être installés.

Prenons .NET 10 :

|Composant|Exemple|Fonction|
|---|---|---|
|SDK|SDK 10.0.x|Développer et compiler|
|Runtime|Runtime 10.0.x|Exécuter les applications console|
|ASP.NET Core Runtime|Runtime 10.0.x|Exécuter les applications Web|
|.NET Desktop Runtime|Runtime 10.0.x|Exécuter les applications Windows Forms et WPF|

Le SDK et les différents runtimes sont des composants distincts.

Un SDK contient le Runtime de base correspondant, mais l'installation du Runtime seul ne fournit pas le SDK.

# 4.2. Identifier les versions installées

Les commandes suivantes s'exécutent dans PowerShell, dans l'invite de commandes ou dans le terminal intégré de Visual Studio.

Afficher les SDK installés :

```powershell
dotnet --list-sdks
```

Exemple :

```
10.0.100
11.0.100
```

Afficher les runtimes installés :

```powershell
dotnet --list-runtimes
```

Exemple :

```
Microsoft.NETCore.App 10.0.15
Microsoft.NETCore.App 11.0.0
Microsoft.AspNetCore.App 10.0.15
Microsoft.AspNetCore.App 11.0.0
Microsoft.WindowsDesktop.App 10.0.15
Microsoft.WindowsDesktop.App 11.0.0
```

Afficher les informations détaillées :

```powershell
dotnet --info
```

Cette commande fournit notamment :

- La version du SDK sélectionnée.
- Les SDK installés.
- Les runtimes disponibles.
- Le système d'exploitation.
- L'architecture utilisée.
- Les chemins d'installation.

# 5. Installer et supprimer les versions de .NET

# 5.1. Installer un SDK .NET

La méthode recommandée consiste à utiliser le site officiel Microsoft :

Téléchargement de .NET

[Télécharger les SDK et runtimes .NET](https://dotnet.microsoft.com/fr-fr/download/dotnet?utm_source=chatgpt.com) 

Procédure :

1. Ouvrir la page de téléchargement.
2. Sélectionner la version souhaitée, par exemple .NET 11.
3. Repérer la rubrique SDK.
4. Télécharger le programme d'installation Windows correspondant à l'architecture souhaitée.
5. Exécuter le programme d'installation.
6. Suivre les instructions.

Il faut bien sélectionner le SDK et non uniquement le Runtime.

Après l'installation, vérifier :

```powershell
dotnet --list-sdks
```

La nouvelle version doit apparaître.

# 5.2. Installer un SDK depuis Visual Studio Installer

Visual Studio dispose de son propre gestionnaire de composants.

![Install Visual Studio and Choose Your Preferred Features | Microsoft Learn](https://images.openai.com/static-rsc-4/cwFtH5we7_Nge78r7hlmYPikzqtSvIrXuWyf2xtS_awI70pSKCRrpUZXs2ogbvDDFWnFERahAY9SbuxUQ_W7-Z_FOG-rY0GOTVhKVTPZJu2uyF4BwWgpt7G24N2ofe-SnFeNxdsr9FI4iKmvqPtfb8svvMyEQ21yIxq6j9DLIj0?purpose=inline)

[](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio?view=visualstudio&utm_source=chatgpt.com)

Procédure :

1. Fermer Visual Studio.
2. Ouvrir Visual Studio Installer.
3. Repérer l'installation de Visual Studio.
4. Cliquer sur Modifier.
5. Ouvrir l'onglet Composants individuels.
6. Rechercher le SDK .NET souhaité.
7. Cocher le composant correspondant.
8. Lancer la modification de l'installation.

Les composants disponibles dépendent de la version de Visual Studio.

La documentation Microsoft indique notamment que Visual Studio 2026 version 18.0 ou ultérieure est nécessaire pour le SDK .NET 10. Pour .NET 11, il faut utiliser une version de Visual Studio 2026 disposant de la prise en charge correspondante.

# 5.3. Désinstaller un SDK ou un Runtime

La désinstallation peut se faire depuis Windows :

1. Ouvrir les Paramètres.
2. Sélectionner Applications.
3. Ouvrir Applications installées.
4. Rechercher le composant .NET concerné.
5. Cliquer sur les trois points.
6. Choisir Désinstaller.

Il faut distinguer les différents composants :

- Microsoft .NET SDK.
- Microsoft .NET Runtime.
- Microsoft ASP.NET Core Runtime.
- Microsoft Windows Desktop Runtime.

La suppression du SDK n'entraîne pas nécessairement celle du Runtime correspondant.

De même, supprimer un Runtime peut empêcher l'exécution de certaines applications qui en dépendent.

Conseil : ne supprimer une version de .NET qu'après avoir vérifié qu'aucun projet ou logiciel ne l'utilise.

# 6. Changer le framework cible d'un projet

Cette opération est très courante dans Visual Studio.

Le framework cible est défini dans le fichier `.csproj`, à l'aide de la propriété `TargetFramework`.

Il est possible de le modifier depuis l'interface de Visual Studio ou directement dans le fichier de configuration.

Méthode 1 : modifier les propriétés du projet

Dans Visual Studio :

1. Ouvrir l'Explorateur de solutions.
2. Faire un clic droit sur le projet.
3. Sélectionner Propriétés.
4. Ouvrir l'onglet Application.
5. Repérer la propriété Framework cible (Target Framework).
6. Sélectionner la version souhaitée.
7. Enregistrer.

![How to Upgrade Umbraco 13 to Umbraco 17 – Complete Step-by-Step Migration Guide](https://images.openai.com/static-rsc-4/bngyqDVGBVhKogpaOmI_RMqi-9m301tebMKrDMUG0rYh3FNczkw6Jwpzcs1bIGdbaUhrKNqh3QqpGGkjzEjuxkXGh0P-i7DEZBwcGDbbLSAga0AlaM3OVpGlKRormekgXsmIaS4T9SBacS1l_bB7qLQqOuc8M-faI66ZxKjnpqc?purpose=inline)

[](https://www.arroact.com/blogs/how-to-convert-umbraco-website-13-to-17/?utm_source=chatgpt.com)

Si la version souhaitée n'apparaît pas, vérifier que le SDK correspondant est installé et que Visual Studio le prend en charge.

Méthode 2 : modifier directement le fichier .csproj

C'est une méthode simple et rapide.

Exemple d'un projet ciblant .NET 10 :

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

Pour passer à .NET 11, il suffit de remplacer :

```xml
<TargetFramework>net10.0</TargetFramework>
```

par :

```xml
<TargetFramework>net11.0</TargetFramework>
```


**Après la modification du framework cible, il faut reconstruire l'application.**

Dans Visual Studio :

1. Enregistrer les modifications.
2. Cliquer sur Nettoyer la solution.
3. Sélectionner Régénérer la solution.
4. Exécuter le programme.

Ou utiliser le terminal :

```powershell
dotnet clean
dotnet restore
dotnet build
dotnet run
```

Attention : changer le framework cible ne signifie pas que le code est automatiquement compatible avec la nouvelle version.

Il faut notamment vérifier les packages NuGet et les éventuelles modifications des API.

# 7. Les nouveautés de .NET 11

.NET 11 est la version publiée en novembre 2026. Elle apporte des améliorations au Runtime, au SDK, aux bibliothèques de classes, à C# et aux différents frameworks applicatifs.

Il ne s'agit pas d'une simple mise à jour corrective : plusieurs fonctionnalités nouvelles sont disponibles.

La documentation officielle est accessible ici :

[What's new in .NET 11 – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview?utm_source=chatgpt.com) .

# 7.1. Les nouveautés principales

Voici les évolutions les plus intéressantes à connaître.

|Domaine|Nouveautés|
|---|---|
|C# 15|Types union et hiérarchies fermées.|
|Runtime|Améliorations des performances et de la gestion asynchrone.|
|Garbage Collector|Améliorations de la gestion mémoire.|
|LINQ|Nouvelles possibilités de jointure.|
|JSON|Améliorations de la sérialisation et de la désérialisation.|
|Collections|Nouvelles fonctionnalités et améliorations des API.|
|Compression|Prise en charge native de Zstandard.|
|Réseau|Améliorations HTTP, DNS et TLS.|
|SDK|Amélioration des outils de compilation et de test.|

# 7.2. C# 15 : les types union

L'une des nouveautés importantes concerne les types union.

Un type union permet de représenter une valeur qui peut appartenir à plusieurs types possibles.

Par exemple, dans une application, un résultat peut être :

- Un étudiant.
- Un message d'erreur.
- Une valeur numérique.

L'intérêt est de représenter explicitement les différents états possibles et de permettre au compilateur de mieux vérifier leur traitement.

Les types union et les hiérarchies fermées constituent une évolution importante pour la programmation orientée objet et la modélisation des données.

# 7.3. Améliorations des opérations asynchrones

.NET 11 poursuit l'amélioration de la programmation asynchrone.

Les opérations utilisant `async` et `await` bénéficient notamment :

- D'une réduction de certains coûts d'exécution.
- D'une amélioration de la gestion des continuations.
- De traces d'exécution plus lisibles.
- D'une réduction de certaines allocations mémoire.

Ces améliorations sont particulièrement intéressantes pour les applications Web et les applications effectuant de nombreuses opérations d'entrée-sortie.

# 7.4. Nouvelles possibilités LINQ

.NET 11 enrichit également LINQ.

De nouvelles possibilités de jointure sont proposées, notamment :

- `FullJoin()` : jointure complète.
- De nouvelles surcharges de `Join()`.
- De nouvelles surcharges de `GroupJoin()`.

Une jointure complète permet de réunir les éléments de deux séquences, y compris ceux qui ne possèdent pas de correspondance dans l'autre séquence.

C'est une fonctionnalité intéressante lorsqu'on travaille avec des données issues de plusieurs collections ou de plusieurs tables.

# 7.5. Améliorations de System.Text.Json

La bibliothèque `System.Text.Json` évolue également.

Elle bénéficie notamment :

- D'une meilleure prise en charge des types union.
- De possibilités supplémentaires pour la sérialisation polymorphique.
- D'une prise en charge de JSON Lines.
- D'améliorations de la génération de code source.
- De nouveaux convertisseurs numériques.

Ces évolutions sont utiles pour les échanges de données entre applications, notamment avec les API Web.

# 7.6. Nouvelles fonctionnalités des bibliothèques .NET

Parmi les autres nouveautés :

- Compression Zstandard intégrée.
- Nouveaux types permettant de travailler avec des flux en mémoire sans recopier systématiquement les données.
- Améliorations des API de traitement des processus.
- Nouveaux outils de manipulation des nombres.
- Améliorations de la sécurité des communications TLS.
- Nouvelles possibilités de résolution DNS.
    

La documentation Microsoft présente l'ensemble des changements : [Détail des nouveautés du Runtime et des bibliothèques .NET 11](https://learn.microsoft.com/dotnet/core/whats-new?utm_source=chatgpt.com) .

# 7.7. Nouveautés du SDK

Le SDK .NET 11 apporte également des améliorations aux outils de développement.

On peut notamment citer :

- Un serveur MSBuild amélioré et activé par défaut.
- Une amélioration de la commande `dotnet test`.
- De nouvelles possibilités pour `dotnet run`.
- Des améliorations de `dotnet watch`.
- Des améliorations des outils de tests.
- Une meilleure gestion des applications compilées avec Native AOT.

Il s'agit principalement d'améliorations de productivité pour les développeurs.

# 9. Synthèse générale

Voici les notions essentielles à retenir.

Les trois notions fondamentales

1 – IDE Visual Studio

+ Le logiciel utilisé pour écrire, organiser, compiler, exécuter et déboguer les programmes.

2 – SDK Kit de développement .NET

+ Les outils nécessaires pour créer et compiler les applications.

3 – Runtime Environnement d'exécution .NET

+ Les composants nécessaires pour exécuter les applications compilées.

Et une quatrième notion : le framework cible

+ La version de .NET pour laquelle le projet est compilé, indiquée dans le fichier `.csproj` avec `TargetFramework`.

# Tableau final de référence

|Opération|Commande ou manipulation|
|---|---|
|Voir les SDK installés|`dotnet --list-sdks`|
|Voir les runtimes installés|`dotnet --list-runtimes`|
|Voir les informations .NET|`dotnet --info`|
|Installer un SDK|Site Microsoft ou Visual Studio Installer|
|Désinstaller un SDK|Applications installées sous Windows|
|Changer de framework|Propriétés du projet ou `.csproj`|
|Compiler|`dotnet build`|
|Exécuter|`dotnet run`|
|Tester|`dotnet test`|
|Publier|`dotnet publish`|

# 10. Documentation officielle Microsoft

- [Visual Studio – Site officiel](https://visualstudio.microsoft.com/fr/?utm_source=chatgpt.com) .
- [Téléchargement des SDK et runtimes .NET](https://dotnet.microsoft.com/fr-fr/download?utm_source=chatgpt.com) .
- [Installer .NET sous Windows](https://learn.microsoft.com/fr-fr/dotnet/core/install/windows?utm_source=chatgpt.com) .
- [Versions et cycle de vie de .NET](https://learn.microsoft.com/fr-fr/dotnet/core/versions/?utm_source=chatgpt.com) .
- [Frameworks cibles .NET](https://learn.microsoft.com/fr-fr/dotnet/standard/frameworks?utm_source=chatgpt.com) .
- [Gestion des frameworks cibles dans Visual Studio](https://learn.microsoft.com/fr-fr/visualstudio/ide/visual-studio-multi-targeting-overview?utm_source=chatgpt.com) .
- [Toutes les nouveautés de .NET 11](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview?utm_source=chatgpt.com) .
- [Annonce officielle de .NET 11](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/?utm_source=chatgpt.com) .