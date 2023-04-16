# Documentation de la classe GameEngine

La classe `GameEngine` est responsable de la gestion de divers aspects du jeu, tels que la hiérarchie des dossiers, les préférences, le style de jeu, la taille, la mémoire et la connectivité. Elle permet également d'enregistrer des arguments de jeu personnalisés, des arguments JVM, la maintenance du jeu, et plus encore.

## Constructeurs

Il existe trois constructeurs disponibles pour la classe `GameEngine` :

1. `public GameEngine(GameFolder folder, GameLinks links, LauncherPreferences lSize, GameStyle style, GameSize size)`
2. `public GameEngine(GameFolder folder, GameLinks links, LauncherPreferences lSize, GameStyle style)`
3. `public GameEngine(GameFolder folder, GameLinks links, LauncherPreferences lSize, GameStyle style, GameForge forgegame)`

Ces constructeurs acceptent différentes combinaisons de paramètres pour créer une nouvelle instance de `GameEngine`.

## Méthodes d'enregistrement

Plusieurs méthodes `reg()` sont disponibles pour enregistrer divers objets ou paramètres avec la classe `GameEngine`. Ces méthodes acceptent différents paramètres, en fonction des objets ou des paramètres à enregistrer.

## Getters et Setters

La classe `GameEngine` fournit un ensemble de méthodes getter et setter pour accéder et modifier diverses propriétés du jeu :

- `getStage()`
- `getLauncherPreferences()`
- `getWidth()`
- `getHeight()`
- `getGameForge()`
- `getGameStyle()`
- `setGameStyle(GameStyle gameStyle)`
- `getGameFolder()`
- `getGameSize()`
- `getGameLinks()`
- `getGameConnect()`
- `getGameMemory()`
- `getGameUpdater()`
- `getGameArguments()`
- `getGameMaintenance()`
- `getMinecraftVersion()`
- `getJVMArguments()`
- `setOnline(boolean bool)`
- `isOnline()`

## Exemple d'utilisation

```java
// Créer une instance de GameEngine avec des paramètres personnalisés
GameFolder folder = new GameFolder("MonDossierJeu");
GameLinks links = new GameLinks("lienJson", "lienIgnore", "lienSupprimer", "lienStatut");
LauncherPreferences lSize = new LauncherPreferences("MonLauncher", 800, 600, true, "emplacementRessource");
GameStyle style = GameStyle.VANILLA;
GameSize size = GameSize.DEFAULT;

GameEngine gameEngine = new GameEngine(folder, links, lSize, style, size);

// Enregistrer des paramètres supplémentaires
GameForge forge = new GameForge("versionForge", "argsForge");
GameConnect connect = new GameConnect("ipServeur", "portServeur");
GameMemory memory = new GameMemory(1024);

gameEngine.reg(links, forge, connect, memory);

// Accéder aux propriétés
int width = gameEngine.getWidth();
int height = gameEngine.getHeight();
boolean isOnline = gameEngine.isOnline();

La classe GameEngine offre un moyen flexible de gérer et de configurer les paramètres et les ressources du jeu, ce qui facilite la gestion des différents styles de jeu, tailles et versions.
