## Rôle et accès

Cette fenêtre modale est la première interface affichée par `Program.Main`. Elle authentifie l'utilisateur auprès de MySQL et initialise les données de sa session. Une connexion réussie ouvre ensuite [le menu](FrmMenu.md) ; si la fenêtre est fermée sans succès, l'application ne lance pas le menu.

## Éléments de l'interface

| Élément | Rôle |
| --- | --- |
| Identifiant (`txtLogin`) | Saisie du compte utilisé pour la connexion à la base. |
| Mot de passe (`txtMdp`) | Saisie masquée par le caractère système. |
| **Se connecter** | Vérifie les champs et tente l'ouverture de session. |
| Message d'erreur | Affiche l'échec de connexion ; masqué quand un champ reçoit le focus. |
| Logo | Illustration sans action associée. |

## Déroulement et contrôles

1. Saisir l'identifiant et le mot de passe, puis cliquer sur **Se connecter**. Entrée dans un champ lance la connexion si l'autre champ n'est pas vide ; sinon le focus passe à l'autre champ.
2. Les champs sont testés contre la chaîne vide, dans l'ordre identifiant puis mot de passe. Une infobulle signale le premier champ manquant ; les espaces seuls ne sont pas explicitement rejetés.
3. `Passerelle.ouvrirSession` ouvre une connexion à la base `gsb` sur `localhost`, puis charge le visiteur et ses données dans un objet `Session`. Les identifiants saisis servent au compte MySQL ; ils ne sont pas créés par ce formulaire.
4. En cas de succès, le résultat de dialogue est `OK` et la session est transmise au menu. En cas d'exception MySQL dont le message contient « Accès refusé », l'interface indique que les identifiants sont incorrects ; les autres exceptions MySQL produisent un message de problème serveur. Les autres exceptions affichent leur message.

## Particularités et limites

- La fenêtre est centrée, non redimensionnable et ne dispose pas de bouton de réduction ou d'agrandissement.
- Un raccourci de développement `Alt+Entrée` préremplit des identifiants codés dans le formulaire ; il ne lance pas directement la connexion. Il devrait être retiré ou réservé aux environnements de développement.
- La distinction des erreurs MySQL dépend du texte et de la langue du message retourné.
- Le formulaire charge les données de session au moment de la connexion ; un échec pendant ce chargement empêche aussi l'ouverture du menu.

## Sources

`Interface\Program.cs`, `Interface\FrmConnexion.cs`, `Interface\FrmConnexion.Designer.cs`, `Donnee\Passerelle.cs` et `Metier\Session.cs`.
