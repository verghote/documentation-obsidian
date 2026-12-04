
Un **package NuGet** est un archive compressée (au format `.nupkg`) qui regroupe du code compilé prêt à être réutilisé ainsi que des métadonnées (nom, version, dépendances, cibles `.NET` compatibles).

**Est-ce finalement juste une DLL ?** Pas exactement : **un package NuGet n'est pas uniquement une DLL**, même s'il contient très souvent une ou plusieurs DLL (les _assemblies_ `.NET`). Il peut également embarquer :

- Des **dépendances** vers d'autres packages NuGet (résolues automatiquement).
- Des **fichiers de configuration**, des scripts **PowerShell**, des fichiers **MSBuild** (`.props` / `.targets`) ou des ressources statiques (images, styles, etc.).
- Les informations de **compatibilité** selon le _Target Framework_ (par exemple `net8.0`, `net10.0`, `.NET Standard`, ou `.NET Framework`).
    

À quoi cela sert-il ? À **partager et réutiliser du code facilement** au sein de l'écosystème `.NET` (depuis [NuGet.org](https://www.nuget.org) ou un dépôt privé) sans copier-coller de sources ni gérer manuellement les chemins de DLL sur chaque poste ou serveur de build.

## Ajouter un package NuGet depuis Visual Studio

Dans **Visual Studio** (y compris les versions récentes comme Visual Studio 2026), l'interface graphique reste la méthode la plus directe pour parcourir les versions et gérer les dépendances :

- Dans l'**Explorateur de solutions**, faites un clic droit sur votre projet (ou sur le nœud **Dépendances** / **Dependencies**) et choisissez **Gérer les packages NuGet…** (_Manage NuGet Packages…_)
    
- Ouvrez l'onglet **Parcourir** (_Browse_), saisissez le nom du package (ex. `MySqlConnector`), sélectionnez la version souhaitée dans le panneau de droite puis cliquez sur **Installer** (_Install_)
    
- Acceptez les conditions de licence si demandé ; Visual Studio met à jour le fichier projet et restaure le package ainsi que ses dépendances
    

## Ajouter un package directement dans le fichier `.csproj`

Vous avez tout à fait raison sur le fonctionnement : modifier manuellement un fichier `.csproj` (au format SDK moderne avec `<PackageReference>`) déclare la dépendance, mais **il faut ensuite restaurer/régénérer** (ou exécuter une commande de restauration) pour que NuGet télécharge réellement le package dans le cache local et que le compilateur prenne en compte ses types.

### 1. Éditer le `.csproj`

Double-cliquez sur le nom du projet dans l'Explorateur de solutions pour ouvrir son `.csproj` et ajoutez un élément `<PackageReference>` (en adaptant la version à celle souhaitée, par exemple `3.0.0` ou une version récente disponible sur NuGet) :

```XML
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="MySqlConnector" Version="3.0.0" />
  </ItemGroup>

</Project>
```

### 2. Régénérer / restaurer le projet

Après avoir enregistré le `.csproj` :

- Dans Visual Studio : lancez **Générer la solution** (_Build Solution_, `Ctrl+Shift+B`) ou **Régénérer la solution** (_Rebuild Solution_) — la restauration NuGet s'exécute automatiquement lors de la génération sur les projets SDK.
    
- En ligne de commande : `dotnet restore` puis `dotnet build` (ou directement `dotnet add package MySqlConnector` qui met à jour le `.csproj` et restaure en une seule étape).
    

## Exemple complet avec `MySqlConnector` et `using MySqlConnector;`

Le package **`MySqlConnector`** est un pilote ADO.NET performant et asynchrone pour MySQL / MariaDB (à distinguer du package officiel Oracle `MySql.Data`).

Une fois le package installé et le projet régénéré, ajoutez **`using MySqlConnector;`** en haut de votre fichier source C# pour accéder aux classes comme `MySqlConnection` et `MySqlCommand` :

```C#
using MySqlConnector;

string connectionString = "Server=localhost;Database=ma_base;User ID=mon_utilisateur;Password=mon_mot_de_passe;";

await using var connection = new MySqlConnection(connectionString);
await connection.OpenAsync();

await using var command = new MySqlCommand("SELECT VERSION();", connection);
object? version = await command.ExecuteScalarAsync();

Console.WriteLine($"Connecté à MySQL / MariaDB. Version : {version}");
```