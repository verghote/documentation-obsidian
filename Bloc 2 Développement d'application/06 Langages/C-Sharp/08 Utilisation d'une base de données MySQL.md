Ce document constitue un guide complet pour intégrer une base de données MySQL dans une application C# moderne, en s'appuyant sur le connecteur officiel et en structurant l'architecture logicielle autour d'une classe `Passerelle`.

# 1. Chargement et configuration du package NuGet

Pour un projet utilisant .NET, l'utilisation du connecteur officiel s'effectue via le package NuGet **`MySqlConnector`**

Depuis le projet Donnee contenant la classe Passerelle :
- Faites un clic droit sur votre projet > **Gérer les packages NuGet** > Recherchez et installez **`MySqlConnector`**.

Il est possible de réaliser cette intégration en ajoutant directement dans la balise "ItemGroup" du fichier Donnee.csproj la clasue suivante :

```Json
<ItemGroup>
	<PackageReference Include="MySqlConnector" Version="3.0.0" />
</ItemGroup>
```
# 2. Établir une connexion à la base de données

## Option A : Connexion par chaîne directe

```C#
string chaineConnexion = "Server=localhost;Database=promotion;User Id=promotion;Password=....";
MySqlConnection cnx = new MySqlConnection(chaineConnexion);

try {
    cnx.Open();
}
catch (MySqlException e) { 
    // e.Message contient le détail technique de l'erreur réseau ou d'authentification
    Console.WriteLine("Erreur : " + e.Message);
}
```

Cette solution n'est valable que dans un contexte pédagogique sans dépôt GitHub associé. puisque le code contient le login et le mot de passe en clair de l'utilisateur.

## Option B : Connexion sécurisée via le fichier de configuration (`appsettings.json`)

Dans les architectures professionnelles, la chaîne de connexion ne doit jamais être codée en dur dans le code source. On utilise le fichier `appsettings.json` combiné avec `Microsoft.Extensions.Configuration`.

1. **Le fichier `appsettings.json` :**
    
```C#
{
  "ConnectionStrings": {
    "MySQL": "Server=localhost;Database=promotion;User=promotion;Pwd=Csv-Json-Xml-MySQL-SQLite"
  }
}
```

Ce fichier doit être placé dans le répertoire de sortie de l'application : bin/debug/net10.0 afin d'être utiliser par l'exécutable.

Pour ce faire il faut modifier la propriété 'Copier dans le répertoire de Sortie' et sélectionner la valeur 'Copier si plus récent'.
Le fichier 'appsettings.json' sera alors copié automatiquement dans le répertoire de sortie.

2. **Le chargement dans le code (Application Console ou Service) :**

```C#
using Metier;
using Microsoft.Extensions.Configuration;
using MySqlConnector;

namespace Donnee;

public class Passerelle {
    static private readonly string chaineConnexion = ObtenirChaineConnexion();

    private static string ObtenirChaineConnexion() {
        IConfiguration configuration = new ConfigurationBuilder()
            .SetBasePath(AppContext.BaseDirectory)
            .AddJsonFile("appsettings.json", optional: false)
            .Build();

        // .GetConnectionString() cherche automatiquement dans la section "ConnectionStrings"
        string? chaine = configuration.GetConnectionString("MySQL");

        if (string.IsNullOrWhiteSpace(chaine)) {
            throw new InvalidOperationException("La chaîne de connexion 'MySQL' est absente ou vide dans appsettings.json.");
        }
        return chaine;
    }

    private static MySqlConnection ouvrirConnexion() {
        var cnx = new MySqlConnection(chaineConnexion);
        try {
            cnx.Open();
            return cnx;
        } catch (MySqlException e) {
            throw new Exception("Impossible d'ouvrir la connexion MySQL : " + e.Message, e);
        }
    }
    ...
}
```

Pour utiliser la classe `ConfigurationBuilder` et lire les fichiers JSON sous .NET, vous devez ajouter le package NuGet suivant à votre projet :  **Microsoft.Extensions.Configuration.Json**

```
Clic droit sur le projet > Gérer les packages NuGet... > Chercher et installer ce package.
```

Le fichier de configuration du projet (Donnee.csproj) est alors modifié en conséquence :

```Json
<ItemGroup>
	<PackageReference Include="MySqlConnector" Version="3.0.0" />
	<PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="10.0.14" />
</ItemGroup>
```

Cependant cette seconde solution engendre toujours un **grave problème de sécurité** : Ce fichier est en clair sur le disque. N'importe quel utilisateur ayant accès à la machine, un malware, ou une fuite accidentelle du code source (si le fichier est mal exclu de Git) expose instantanément les identifiants administrateurs de la base de données

## Option C : Connexion sécurisée via le fichier de configuration 

Elle reprend le principe de la version B mais en protégeant le fichier "appconfig.json" par le mécanisme des User Secrets

Le fichier appsettings.json présent dans le projet ne contient plus que des valeurs vides ou par défaut :

```json
{ "ConnectionStrings": { "MySQL": ""}}
```

Les véritables identifiants sont enregistrés hors du dossier du projet, dans votre profil utilisateur protégé du système d'exploitation :

```
C:\Users\nomUser\AppData\Roaming\Microsoft\UserSecrets\identifiant_unique\secrets.json
```

Pour mettre en œuvre ce mécanisme sécurisé, il faut saisir les commandes suivantes dans le terminal de Visual Studio (Affichage > Terminal)

```batch
Cd donnee
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:MySQL" "Server=localhost;Database=promotion;User=promotion;Pwd=Csv-Json-Xml-MySQL-SQLite"
```

Même si on pousse son code sur un dépôt distant (GitHub), le mot de passe réel reste stocké localement sur la machine et ne fuite jamais.

**dotnet user-secrets init**  génère un UserSecretsId et ajoute automatiquement sa valeur dans le fichier de configuration du projet donnee.csproj :

```XML
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
       <ImplicitUsings>enable</ImplicitUsings>
       <Nullable>enable</Nullable>
       <UserSecretsId>4a6f4553-5299-46fc-8ed5-a138a2f6a79e</UserSecretsId>
</PropertyGroup>
```

La seconde commande crée un répertoire dont le nom correspond au UserSecretsId et y ajoute le  fichier secrets.json.

Répertoire créé :
```
C:\Users\_NomUser_\AppData\Roaming\Microsoft\UserSecrets\4a6f4553-5299-46fc-8ed5-a138a2f6a79e
```

Fichier secrets.json
```json
{
  "ConnectionStrings:MySQL": "Server=localhost;Database=magasin;User=gerant;Pwd=Csv-Json-Xml-MySQL-SQLite"
}
```

Il est possible" de vérifier le contenu du fichier en tapant dans le terminal la commande suivante :

```
dotnet user-secrets list
```

Il est possible de modifier la chaine de connexion en relançant la commande dotnet user-secrets set ou en modifiant directement le fichier 

Pour ouvrir directement le fichier depuis l'explorateur, dans la barre d'adresse saisir
```
%APPDATA%\Microsoft\UserSecrets\
```

Il est possible de supprimer complétement la clé
```
dotnet user-secrets remove "ConnectionStrings:MySQL"
```

Pour récupérer les paramètres de connexion, il suffit d'ajouter dans la méthode ObtenirChaineConnexion() de la classe Passerelle la ligne suivante : 
            **.AddUserSecrets(typeof(Passerelle).Assembly)**

```C#
private static string **ObtenirChaineConnexion**() {
  IConfiguration configuration = new **ConfigurationBuilder**()
       .SetBasePath(AppContext.BaseDirectory)
       .AddJsonFile("appsettings.json", optional: false)
       .AddUserSecrets(typeof(Passerelle).Assembly)
       .Build();
  ...
}    
```

Cette ligne supplémentaire nécessite l'ajout du package NuGet suivant dans le projet Donnee :

·       Microsoft.Extensions.Configuration.UserSecrets

```json
<ItemGroup>
		<PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="11.0.0" />
		<PackageReference Include="Microsoft.Extensions.Configuration.UserSecrets" Version="11.0.0" />
		<PackageReference Include="MySqlConnector" Version="3.0.0" />
	</ItemGroup>
```

# 3. Les 3 classes fondamentales du pilote

Le pilotage de la base de données repose principalement sur trois classes de base :

| **Classe**      | **Rôle principal**                                                                                                                                        |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MySqlConnection | Permet de définir les caractéristiques de la connexion et d'ouvrir/fermer la liaison physique vers le serveur MySQL.                                      |
| MySqlCommand    | Permet de porter et d'exécuter des requêtes SQL (commandes textuelles ou procédures stockées) sur la base de données.                                     |
| MySqlDataReader | Un curseur en lecture seule et orienté avant qui permet de parcourir efficacement le résultat d'une requête de type `SELECT` retournant plusieurs lignes. |
# 4. Référence technique des classes

## A. La classe `MySqlConnection`

|**Membre**|**Type**|**Rôle / Description**|
|---|---|---|
|**`MySqlConnection(chaine)`**|Constructeur|Initialise une connexion à l'aide d'une chaîne de connexion valide.|
|**`Open()`**|Méthode|Ouvre la liaison physique. Génère une exception `MySqlException` en cas d'échec.|
|**`Close()`**|Méthode|Ferme explicitement la connexion.|
|**`ConnectionString`**|Propriété|Obtient ou définit la chaîne de connexion associée.|

## B. La classe `MySqlCommand`

|**Membre**|**Type**|**Rôle / Description**|
|---|---|---|
|**`MySqlCommand()`**|Constructeur|Constructeur par défaut (les propriétés doivent être alimentées ensuite).|
|**`MySqlCommand(req, cnx)`**|Constructeur|Surcharge associant directement la requête SQL et l'objet de connexion.|
|**`ExecuteNonQuery()`**|Méthode|Exécute une requête de mise à jour (`INSERT`, `UPDATE`, `DELETE`). Retourne le nombre de lignes affectées.|
|**`ExecuteScalar()`**|Méthode|Exécute une requête ne retournant qu'une seule valeur (ex: `SELECT COUNT(*)`). Retourne un `object` à convertir.|
|**`ExecuteReader()`**|Méthode|Exécute une requête de sélection et retourne un `MySqlDataReader` (curseur).|
|**`CommandText`**|Propriété|Texte de la requête SQL, nom de table ou nom de procédure stockée.|
|**`CommandType`**|Propriété|Indique le type de commande (`CommandType.Text` ou `CommandType.StoredProcedure`).|
|**`Parameters`**|Propriété|Collection/dictionnaire des paramètres sécurisés de la commande.|

## Méthodes et propriétés de la collection `Parameters` :

- **`AddWithValue("nom", valeur)`** : Ajoute un paramètre identifié par `@nom` et initialisé avec sa valeur. 
    
- **`Add("nom", MySqlDbType.VarChar, taille)`** : Déclare un paramètre typé (utile notamment pour les paramètres en sortie `out` ou les chaînes de caractères `VarChar` de taille spécifique).
    
- **`Clear()`** : Vide la collection des paramètres.
    
- **`Value`**, **`Direction`**, **`SqlDbType`**, **`Size`** : Propriétés d'un paramètre individuel pour configurer sa direction (`ParameterDirection.Input`, `Output`, etc.).


## C. La classe `MySqlDataReader` (Le curseur)

Permet de parcourir les enregistrements ligne par ligne.

|**Membre**|**Rôle / Description**|
|---|---|
|**`FieldCount`**|Nombre de colonnes présentes dans la ligne en cours.|
|**`Read()`**|Avance le curseur à l'enregistrement suivant. Retourne `false` s'il n'y a plus de lignes.|
|**`Close()`**|Ferme le lecteur de données et libère le flux.|
|**`GetString(nom)`, `GetInt32(nom)`, etc.**|Méthodes typées de récupération de données par nom de colonne (ou par index entier commençant à 0).|
|**`IsDBNull(index)`**|Retourne `true` si la colonne contient une valeur `NULL` en base de données. **Indispensable** pour éviter les plantages lors de la lecture de champs optionnels.|



# 5. La gestion automatique des ressources : l'instruction `using`

En C#, certains objets utilisent des ressources externes qui doivent être explicitement libérées lorsqu'on n'en a plus besoin : connexions à une base de données, fichiers, flux réseau, etc.

Ces objets implémentent généralement l'interface `IDisposable`, qui fournit la méthode `.Dispose()` permettant de libérer les ressources utilisées.

Il est indispensable de garantir cette libération, même lorsqu'une erreur (exception) survient pendant l'exécution du programme. Dans le cas contraire, des ressources peuvent rester mobilisées inutilement. Par exemple, des connexions non libérées peuvent finir par saturer le nombre de connexions autorisées par un serveur de base de données.

Pour automatiser cette opération, C# propose l'instruction **`using`**.

## 5.1. La syntaxe moderne : `using var` (recommandée)

Depuis C# 8.0, il est possible d'utiliser la déclaration `using var`.

Cette syntaxe permet de déclarer une ressource qui sera automatiquement libérée à la fin du bloc englobant, même si une exception survient.

Il suffit d'ajouter le mot-clé `using` devant la déclaration de la variable.

**Exemple :**

```C#
using var cnx = new MySqlConnection(chaineConnexion);

cnx.Open();

// ... exécution des requêtes ...

// La connexion est automatiquement libérée
// à la fin du bloc englobant.
```

**Avantages :**

- Le code reste linéaire et facile à lire.
- Il évite les imbrications successives de blocs `using`.
- La libération de la ressource est garantie, y compris en cas d'exception.

C'est la syntaxe à privilégier dans les nouveaux développements lorsque la durée de vie de la ressource correspond à celle du bloc englobant.

## 5.2. La syntaxe traditionnelle : `using (...) { }`

Il est également possible d'utiliser la syntaxe traditionnelle de `using`, qui délimite explicitement la durée de vie de la ressource à l'aide d'accolades.

**Exemple :**

```C#
using (var cnx = new MySqlConnection(chaineConnexion))
{
    cnx.Open();

    // ... exécution des requêtes ...

} // La connexion est automatiquement libérée ici.
```

Cette syntaxe reste parfaitement valide et présente un intérêt particulier lorsque l'on souhaite limiter précisément la durée de vie d'une ressource.

Par exemple, si une méthode effectue plusieurs opérations indépendantes, il peut être intéressant de libérer une connexion dès que son utilisation est terminée, sans attendre la fin de la méthode.

**Son principal inconvénient** apparaît lorsqu'il faut gérer plusieurs ressources imbriquées (une connexion, une commande, un lecteur de résultats, etc.). Les blocs `using` successifs peuvent alors provoquer une multiplication des niveaux d'indentation, parfois appelée _Pyramid of Doom_.

## 5.3. Exemple avec un lecteur de résultats

Les deux syntaxes permettent de parcourir les résultats d'une requête et de libérer automatiquement le lecteur à la fin de son utilisation.

Exemple avec la syntaxe traditionnelle :

```C#
using (var curseur = cmd.ExecuteReader())
{
    while (curseur.Read())
    {
        string code = curseur.GetString("code");
        string nom = curseur.GetString("nom");

        magasin.ajouterRayon(new Rayon(code, nom));
    }
}
```

Ici, le lecteur est automatiquement libéré dès que l'exécution quitte le bloc `using`, que le parcours soit terminé normalement ou qu'une exception survienne.

**À retenir :** les deux syntaxes assurent la même garantie de libération des ressources. On privilégiera généralement `using var` pour sa simplicité, et `using (...) { }` lorsque l'on souhaite délimiter explicitement et précisément la durée de vie d'une ressource.
# 6. Exécution des requêtes SQL

### A. Requête retournant une seule valeur (`ExecuteScalar`)

```C#
using var cnx = ouvrirConnexion();
using var cmd = cnx.CreateCommand();

// 1. Requête retournant une seule valeur
cmd.CommandText = "SELECT nom FROM client WHERE id = 1;";
string unNom = (string) cmd.ExecuteScalar();

// 2. Autre requête avec le même objet commande
cmd.CommandText = """
      SELECT COUNT(*) 
      FROM client;
""";
int nb = Int32.Parse(cmd.ExecuteScalar().ToString()!);

// 3. Gestion sécurisée si le résultat peut être NULL en base
cmd.CommandText = """
    SELECT email 
    FROM client 
    WHERE id = 999;
""";
object valeur = cmd.ExecuteScalar();

if (valeur != null && valeur != DBNull.Value) {
    string email = (string)valeur;
    // Traitement
}
```

On privilégiera l'utilisation des chaines de caractères brutes (""" ... """) pour délimiter les requêtes SQL.
Les **Raw String Literals** (chaînes de caractères brutes) sont l'équivalent direct et moderne du **Heredoc** en PHP.
## B. Requête de sélection retournant plusieurs lignes (`ExecuteReader`)

```C#
using var cnx = ouvrirConnexion();
using var cmd = cnx.CreateCommand();

List<Produit> lesProduits = new List<Produit>();
string sql = "SELECT id, nom, prix FROM produit WHERE idCategorie = @idCategorie";



using var cmd = new MySqlCommand(sql, cnx);
cmd.Parameters.AddWithValue("@idCategorie", idCategorie);

using var curseur = cmd.ExecuteReader();
while (curseur.Read()) {
    int id = curseur.GetInt32("id");
    string nom = curseur.GetString("nom");
    
    // Gestion propre des valeurs potentiellement NULL
    decimal prix = curseur.IsDBNull("prix") ? 0 : curseur.GetDecimal("prix");

    lesProduits.Add(new Produit(id, nom, prix));
}

List<Produit> lesProduits = new List<Produit>();
string sql = "SELECT id, nom, prix FROM produit WHERE idCategorie = @idCategorie";

using var cnx = ouvrirConnexion();
using var cmd = new MySqlCommand(sql, cnx);

cmd.Parameters.AddWithValue("@idCategorie", idCategorie);

using var curseur = cmd.ExecuteReader();
while (curseur.Read()) {
    int id = curseur.GetInt32("id");
    string nom = curseur.GetString("nom");
    
    // Gestion propre des valeurs potentiellement NULL
    decimal prix = curseur.IsDBNull("prix") ? 0 : curseur.GetDecimal("prix");

    lesProduits.Add(new Produit(id, nom, prix));
}
```
## C. Requêtes de mise à jour (`ExecuteNonQuery`)

Pour les opérations `INSERT`, `UPDATE` ou `DELETE` sans paramètre :

```C#
string sql = """
   DELETE FROM produit 
   WHERE id = 1;
""";
using var cmd = new MySqlCommand(sql, cnx);
cmd.ExecuteNonQuery();
```

Pour les requêtes paramétrées (pour éviter les injections SQL) :

```C#
string sql = """
    UPDATE produit 
      SET prix = @prix 
      WHERE id = @id;
""";
using var cmd = new MySqlCommand(sql, cnx);

cmd.Parameters.AddWithValue("@prix", prix);
cmd.Parameters.AddWithValue("@id", code);

cmd.ExecuteNonQuery(); 
```

Dans cette première solution, le type des données déterminé par le driver ce qui dans certains cas (décimal, int etc.) peut poser problème.

Il est recommandé d'utiliser ma méthode Add

```C#
using var cmd = new MySqlCommand(sql, cnx);

cmd.Parameters.Add("@prix", MySqlDbType.Decimal).Value = prix;
cmd.Parameters.Add("@id", MySqlDbType.Int32).Value = code;

cmd.ExecuteNonQuery();
```

Il est possible de définir dans en premier temps des objets MySqlParameter puis de les ajouter dans la collection :

```C#
using var cmd = new MySqlCommand(sql, cnx); 
// Instanciation du paramètre
var paramPrix = new MySqlParameter("@prix", MySqlDbType.Decimal); 
// alimentation de la valeur
paramPrix.Value = prix; 
// Ajout dans la collection
cmd.Parameters.Add(paramPrix); 

var paramId = new MySqlParameter("@id", MySqlDbType.Int32); 
paramId.Value = code; 
cmd.Parameters.Add(paramId); 

cmd.ExecuteNonQuery();
```

Nous pouvons utiliser l'initialisateur d'objet pour une version plus compacte

```C#
cmd.Parameters.Add(new MySqlParameter("@prix", MySqlDbType.Decimal) { Value = prix });
cmd.Parameters.Add(new MySqlParameter("@id", MySqlDbType.Int32) { Value = code });
```

Pour une requête paramètrée contenu dans une boucle d'insertion :
    
```C#
sql = """
   INSERT INTO Produit (id, designation) 
   VALUES (@id, @designation);
""";
using var cmd = new MySqlCommand(sql, cnx);
cmd.Parameters.Add("id", MySqlDbType.Int32);
cmd.Parameters.Add("designation", MySqlDbType.VarChar, 50);

foreach (Produit unProduit in lesProduits) {
    cmd.Parameters["id"].Value = unProduit.Reference;
    cmd.Parameters["designation"].Value = unProduit.Designation;
    cmd.ExecuteNonQuery();
}
```

Il est toujours possible d'utiliser la méthode AddWithValue dans une itération mais il faut penser à vider la collection des paramètres au début de chaque itération :
```C#
string sql = """
   INSERT INTO Produit (id, designation) 
   VALUES (@id, @designation);
""";
using var cmd = new MySqlCommand(sql, cnx); 
foreach (Produit unProduit in lesProduits) { 
    cmd.Parameters.Clear(); // Nettoie les paramètres du tour précédent
    cmd.Parameters.AddWithValue("@id", unProduit.Reference); 
    cmd.Parameters.AddWithValue("@designation", unProduit.Designation); 
    cmd.ExecuteNonQuery(); 
}
```

Pas besoin de déclarer les types en amont (`SqliteType.Text`, etc.). .NET devine tout seul le type à partir de la valeur de l'objet

## D. Récupération d'un ID auto-incrémenté après un INSERT

```C#
cmd.CommandText = "SELECT last_insert_id();";
object valeur = cmd.ExecuteScalar();
if (valeur != null) { 
    int dernierId = Int32.Parse(valeur.ToString()!); 
}
```

# 6. Utilisation des procédures et fonctions stockées

Les procédures stockées encapsulent la logique SQL directement sur le serveur SGBD.

## A. Appel d'une procédure stockée (Retour de curseur)

```C#
MySqlCommand cmd = new MySqlCommand() {
     Connection = cnx,
     CommandText = "getLesVisiteurs",
     CommandType = CommandType.StoredProcedure,
};

cmd.Parameters.AddWithValue("_idVisiteur", id);
using var curseur = cmd.ExecuteReader();
while (curseur.Read()) {
   string nom = curseur.GetString("nom");
}
```

## B. Appel d'une procédure avec paramètre en sortie (`OUT`)

```C#
MySqlCommand cmd = new MySqlCommand() {
    Connection = cnx,
    CommandText = "ajouterRendezVous",
    CommandType = CommandType.StoredProcedure,
};

cmd.Parameters.AddWithValue("_idPraticien", idPraticien);
cmd.Parameters.AddWithValue("_idMotif", idMotif);
cmd.Parameters.AddWithValue("_dateEtHeure", uneDate);

// Déclaration du paramètre de sortie OUT
cmd.Parameters.Add("_idVisite", MySqlDbType.Int32);
cmd.Parameters["_idVisite"].Direction = ParameterDirection.Output;

try {
    cmd.ExecuteNonQuery();
    int idVisite = (Int32)cmd.Parameters["_idVisite"].Value;
} catch (MySqlException e) {
    Console.WriteLine("Erreur SQL : " + e.Message);
}
```
# 7. Gestion des transactions

Une transaction garantit l'atomicité d'un ensemble d'opérations : **tout réussit, ou tout est annulé (`Rollback`)**.

Exemple : suppression suivi de l'insertion de nombreux enregistrement
```C#
public static void enregistrer(List<Etudiant> liste) {
    if (liste == null || liste.Count == 0) {
       return;
    }
    
    using var cnx = ouvrirConnexion();
    using var transaction = cnx.BeginTransaction();

    try {
        // 1. Suppression des anciens enregistrements
        string sqlDelete = "DELETE FROM etudiant";
        using var cmdDelete = new MySqlCommand(sqlDelete, cnx, transaction);
        cmdDelete.ExecuteNonQuery();

        // 2. Insertion des nouveaux enregistrements
        string sqlInsert = """
             INSERT INTO etudiant (nom, prenom, `option`, promotion) 
             VALUES (@nom, @prenom, @option, @promotion);
	    """;
        using var cmdInsert = new MySqlCommand(sqlInsert, cnx, transaction);

        cmdInsert.Parameters.Add("@nom", MySqlDbType.VarChar, 20);
        cmdInsert.Parameters.Add("@prenom", MySqlDbType.VarChar, 20);
        cmdInsert.Parameters.Add("@option", MySqlDbType.VarChar, 4);
        cmdInsert.Parameters.Add("@promotion", MySqlDbType.Int32);

        foreach (Etudiant e in liste) {
            cmdInsert.Parameters["@nom"].Value = e.Nom;
            cmdInsert.Parameters["@prenom"].Value = e.Prenom;
            cmdInsert.Parameters["@option"].Value = e.Option;
            cmdInsert.Parameters["@promotion"].Value = e.Promotion;
            cmdInsert.ExecuteNonQuery();
        }

        transaction.Commit();
    } catch {
        transaction.Rollback();
        throw;
    }
}
```

Cette solution est simple à mettre en oeuvre mais boucle foreach génère autant d'allers-retours réseau (_round-trips_) avec le serveur MySQL, ce qui pénalise lourdement les performances.

Exemple optimisé : une requête de suppression suivie d'une seule requête insert contenant tous les enregistrements à ajouter

```C#
public static void enregistrerMultiRow(List<Etudiant> liste) {
    if (liste == null || liste.Count == 0) {
       return;
    }

    using var cnx = ouvrirConnexion();
    using var transaction = cnx.BeginTransaction();

    try {
        // 1. Suppression des anciens
        string sqlDelete = "DELETE FROM etudiant";
        using var cmdDelete = new MySqlCommand(sqlDelete, cnx, transaction);
        cmdDelete.ExecuteNonQuery();

        // 2. Construction dynamique de la requête groupée
        var sb = new System.Text.StringBuilder("INSERT INTO etudiant (nom, prenom, `option`, promotion) VALUES ");
        using var cmdInsert = new MySqlCommand();
        cmdInsert.Connection = cnx;
        cmdInsert.Transaction = transaction;

        for (int i = 0; i < liste.Count; i++) {
            if (i > 0) sb.Append(", ");
            // Injection de paramètres nommés uniques pour chaque ligne
            sb.Append($"(@nom{i}, @prenom{i}, @option{i}, @promotion{i})");

            cmdInsert.Parameters.AddWithValue($"@nom{i}", liste[i].Nom);
            cmdInsert.Parameters.AddWithValue($"@prenom{i}", liste[i].Prenom);
            cmdInsert.Parameters.AddWithValue($"@option{i}", liste[i].Option);
            cmdInsert.Parameters.AddWithValue($"@promotion{i}", liste[i].Promotion);
        }

        cmdInsert.CommandText = sb.ToString();
        cmdInsert.ExecuteNonQuery();

        transaction.Commit();
    } catch {
        transaction.Rollback();
        throw;
    }
}
```

Le code est plus complexe, il faut construire dynamiquement la chaîne de caractères SQL et la collection de paramètres en fonction de la taille de la liste.
Mais surtout, il faudrait prendre en compte la limite de taille d'une requête sur le serveur ce qui n'est pas fait ici.

Pour des volumes très importants (plusieurs milliers ou millions de lignes), `MySqlConnector` propose des classes spécialisées comme `MySqlBulkCopy` ou `MySqlBulkLoader`.

- Sous le capot, ces outils utilisent la commande native MySQL `LOAD DATA INFILE` pour injecter les données en mémoire de manière ultra-rapide (via un flux de données ou un `DataTable`).

```C#
public static void enregistrerBulkCopy(List<Etudiant> liste) {
    if (liste == null || liste.Count == 0) {
        return;
    }

    // 1. Création d'un DataTable structuré en mémoire aux dimensions de la table
    var dt = new System.Data.DataTable();
    dt.Columns.Add("nom", typeof(string));
    dt.Columns.Add("prenom", typeof(string));
    dt.Columns.Add("option", typeof(string));
    dt.Columns.Add("promotion", typeof(int));

    // Remplissage du DataTable avec les objets de la liste
    foreach (var e in liste) {
        dt.Rows.Add(e.Nom, e.Prenom, e.Option, e.Promotion);
    }

    using var cnx = ouvrirConnexion();
    using var transaction = cnx.BeginTransaction();

    try {
        // Vider la table existante
        using var cmdDelete = new MySqlCommand("DELETE FROM etudiant", cnx, transaction);
        cmdDelete.ExecuteNonQuery();

        // 2. Utilisation de MySqlBulkCopy pour balancer tout le DataTable d'un bloc
        var bulkCopy = new MySqlBulkCopy(cnx, transaction) {
            DestinationTableName = "etudiant"
        };
        
        bulkCopy.WriteToServer(dt); // Envoi massif optimisé

        transaction.Commit();
    } catch {
        transaction.Rollback();
        throw;
    }
}
```

Par mesure de sécurité, le serveur interdit par défaut l'importation de fichiers locaux, et la bibliothèque bloque également l'opération côté client si la connexion n'y autorise pas explicitement l'accès.

Cette version ne peut fonctionner que si  :

+ La chaine de connexion  comporte l'option AllowLoadLocalInfile=true

string chaineConnexion = "Server=localhost;Database=nomBase;Uid=nomUser;Pwd=xxx;AllowLoadLocalInfile=true;";

+ Le serveur ne bloque pas la fonctionnalité

Il faut pour cela activer globalement la fonctionnalité sur le serveur en lançant la commande suivant via phpMyAdmin

SET GLOBAL local_infile = 1;
# 8. L'architecture propre : La classe `Passerelle` (DAL)

Dans une architecture logicielle moderne en C#, la séparation des responsabilités est un principe fondamental. La classe `Passerelle` joue un rôle clé dans cette organisation en faisant office de pont exclusif entre la base de données et l'application.

La classe Passerelle prend en charge : 

1. **La centralisation de la chaîne de connexion** : Grâce au pattern `IConfiguration` et `ConfigurationBuilder()`, la passerelle lit dynamiquement le fichier `appsettings.json` au démarrage pour récupérer la configuration de la base sans rien coder en dur.

```C#
static private readonly string chaineConnexion = ObtenirChaineConnexion();

private static string ObtenirChaineConnexion() {
    IConfiguration configuration = new ConfigurationBuilder()
        .SetBasePath(AppContext.BaseDirectory)
        .AddJsonFile("appsettings.json", optional: false)
        .AddUserSecrets(typeof(Passerelle).Assembly)
        .Build();

    // .GetConnectionString() cherche automatiquement dans la section "ConnectionStrings"
    string? chaine = configuration.GetConnectionString("MySQL");

    if (string.IsNullOrWhiteSpace(chaine)) {
        throw new InvalidOperationException("La chaîne de connexion 'MySQL' est absente ou vide dans appsettings.json.");
    }

    return chaine;
}
```

2. **L'ouverture sécurisée (`ouvrirConnexion`)** : Une méthode privée mutualise la création de l'objet `MySqlConnection` et intercepte les exceptions `MySqlException` pour renvoyer une erreur claire si le serveur est injoignable.

```C#
private static MySqlConnection ouvrirConnexion() {
    var cnx = new MySqlConnection(chaineConnexion);

    try {
        cnx.Open();
        return cnx;
    } catch (MySqlException e) {
        cnx.Dispose();
        throw new Exception("Impossible d'ouvrir la connexion MySQL : " + e.Message, e);
    }
}
```

3. **Le chargement en mémoire 
    
    - Elle exécute les requêtes `SELECT` SQL permettant d'alimenter la structure de données en mémoire constituée de collections, de dictionnaires et autres objets,        
    
Exemple : une seule table chargé en mémoire
```C#
 public static List<Etudiant> getLesEtudiants() {
    var liste = new List<Etudiant>();
    string sql = "SELECT nom, prenom, `option`, promotion FROM etudiant ORDER BY nom, prenom";

    using var cnx = ouvrirConnexion();
    using var cmd = new MySqlCommand(sql, cnx);
    using var curseur = cmd.ExecuteReader();

    while (curseur.Read()) {
        string nom = curseur.GetString("nom");
        string prenom = curseur.GetString("prenom");
        string option = curseur.GetString("option");
        int promotion = curseur.GetInt32("promotion");
        liste.Add(new Etudiant(nom, prenom, option, promotion));
    }

    return liste;
}
```

Exemple : Lecture de plusieurs tables afin d'alimenter une structure de données complexe

```C#
public static Session chargerDonneesSession(MySqlConnection cnx)
        {
            string nomVisiteur = getNomVisiteur(cnx);

            var lesMotifs = chargerLesMotifs(cnx);
            var lesTypesPraticien = chargerLesTypesPraticien(cnx);
            var lesSpecialites = chargerLesSpecialites(cnx);
            var lesFamilles = chargerLesFamilles(cnx);
            var lesMedicaments = chargerLesMedicaments(cnx, lesFamilles);
            var mesVilles = chargerMesVilles(cnx);
            var mesPraticiens = chargerMesPraticiens(cnx, lesTypesPraticien, lesSpecialites);
            var mesVisites = chargerMesVisites(cnx, lesMotifs, mesPraticiens, lesMedicaments);

            chargerMesEchantillons(cnx, mesVisites, lesMedicaments);

            return new Session(
                nomVisiteur,
                lesMotifs,
                lesTypesPraticien,
                lesSpecialites,
                lesFamilles,
                lesMedicaments,
                mesVilles,
                mesPraticiens,
                mesVisites
            );
        }
```

4. **La prise en charge des opérations ciblées (CRUD : Create, Read, Update, Delete).

Exemple
```C#
public static void InsererEtudiant(Etudiant e) {
    string sql = "INSERT INTO etudiant (nom, prenom, `option`, promotion) VALUES (@nom, @prenom, @option, @promotion)";

    using var cnx = ouvrirConnexion();
    using var cmd = new MySqlCommand(sql, cnx);

    cmd.Parameters.AddWithValue("@nom", e.Nom);
    cmd.Parameters.AddWithValue("@prenom", e.Prenom);
    cmd.Parameters.AddWithValue("@option", e.Option);
    cmd.Parameters.AddWithValue("@promotion", e.Promotion);

    cmd.ExecuteNonQuery();
}
```

```C#
public static void ModifierEtudiant(string ancienNom, string ancienPrenom, Etudiant nouvelEtudiant) {
    string sql = @"UPDATE etudiant 
                    SET nom = @nouveauNom, prenom = @nouveauPrenom, `option` = @option, promotion = @promotion 
                    WHERE nom = @ancienNom AND prenom = @ancienPrenom";

    using var cnx = ouvrirConnexion();
    using var cmd = new MySqlCommand(sql, cnx);

    cmd.Parameters.AddWithValue("@nouveauNom", nouvelEtudiant.Nom);
    cmd.Parameters.AddWithValue("@nouveauPrenom", nouvelEtudiant.Prenom);
    cmd.Parameters.AddWithValue("@option", nouvelEtudiant.Option);
    cmd.Parameters.AddWithValue("@promotion", nouvelEtudiant.Promotion);
    cmd.Parameters.AddWithValue("@ancienNom", ancienNom);
    cmd.Parameters.AddWithValue("@ancienPrenom", ancienPrenom);

    int lignesAffectees = cmd.ExecuteNonQuery();
    if (lignesAffectees == 0) {
        throw new InvalidOperationException("Aucun étudiant trouvé avec ces critères pour la modification.");
    }
}
```

```C#
public static void SupprimerEtudiant(string nom, string prenom) {
    string sql = "DELETE FROM etudiant WHERE nom = @nom AND prenom = @prenom";

    using var cnx = ouvrirConnexion();
    using var cmd = new MySqlCommand(sql, cnx);

    cmd.Parameters.AddWithValue("@nom", nom);
    cmd.Parameters.AddWithValue("@prenom", prenom);

    cmd.ExecuteNonQuery();
}
```
# 9. Bonnes pratiques indispensables intégrées

- **Utilisation de l'instruction `using`** : `using var cnx = ...` garantit que la connexion à la base de données et les commandes SQL sont proprement fermées et libérées de la mémoire dès qu'elles sortent du bloc de code, évitant ainsi les fuites de connexions (_connection leaks_).
    
- **Utilisation des paramètres (`Parameters.AddWithValue`)** : L'utilisation de paramètres nominatifs (`@nom`, `@prenom`) est **obligatoire** pour se prémunir totalement des attaques par **injection SQL**. On ne concatène jamais des variables directement dans du texte SQL.
    
- **Gestion des transactions (`BeginTransaction`)** : L'usage d'une transaction garantit qu'en cas d'erreur au milieu d'un traitement lourd, un `Rollback()` annule toutes les modifications pour laisser la base de données dans un état cohérent.
# 10. Comparatif avec PDO (en PHP)

### 1. Les équivalences conceptuelles

|Concept|En PHP (PDO)|En C# (`MySqlConnector`)|Rôle|
|---|---|---|---|
|**Connexion**|`new PDO(...)`|`new MySqlConnection(...)`|Ouvre la liaison physique avec le serveur SGBD.|
|**Requête / Commande**|`$pdo->prepare($sql)` ou `$pdo->query($sql)`|`new MySqlCommand(sql, cnx)`|Porte l'ordre SQL à exécuter.|
|**Paramètres**|`$stmt->execute([':id' => $val])`|`cmd.Parameters.AddWithValue("@id", val)`|Sécurise les données contre les injections SQL.|
|**Lecture de lignes**|`$stmt->fetchAll()` / `$stmt->fetch()`|`cmd.ExecuteReader()` + boucle `curseur.Read()`|Parcourt les résultats d'un `SELECT`.|
|**Écriture / Mise à jour**|`$stmt->execute()` (sur INSERT/UPDATE)|`cmd.ExecuteNonQuery()`|Exécute une action sans retour de données.|
### 2. Les différences fondamentales

#### A. Agnostique vs Spécifique

- **PDO** est une **couche d'abstraction universelle**. En changeant simplement le DSN (`mysql:host=...` par `sqlite:...`), tu peux basculer d'une base de données à une autre sans changer le reste de ton code PHP.
    
- **MySqlConnector** est une bibliothèque **spécifique à MySQL** pour .NET. Elle exploite toutes les optimisations propres au protocole MySQL (notamment l'asynchrone poussé). Si tu veux l'équivalent agnostique en .NET, il faut utiliser les interfaces génériques (`IDbConnection`), mais on l'a vu, ce n'est pas le choix le plus simple pour débuter.
#### B. Gestion des curseurs et de la mémoire

- **En PHP (PDO)**, avec des méthodes comme `fetchAll(PDO::FETCH_ASSOC)`, les résultats sont souvent ramenés d'un bloc en mémoire vive sous forme de tableau associatif.
    
- **En C# (`MySqlDataReader`)**, le curseur fonctionne en flux tendu orienté vers l'avant (_forward-only_) pour économiser la mémoire. Il lit les enregistrements **un par un** directement depuis le réseau sans tout charger en mémoire, ce qui est beaucoup plus performant pour de très volumineux jeux de données, mais exige de consommer le lecteur ligne par ligne dans une boucle `while`.
#### C. Le cycle de vie des ressources

- **En PHP**, le ramasse-miettes (_garbage collector_) de PHP nettoie généralement les connexions à la fin du script de manière implicite.
    
- **En C#**, la gestion de la mémoire est gérée par le CLR, mais les connexions réseau ouvrent des descripteurs critiques. C'est pour cela que l'instruction **`using var`** est indispensable pour forcer une fermeture immédiate et propre (`.Dispose()`) dès que la méthode se termine.