In the game, each planet acts as its own independent level that gets traversed through as the player progresses. As such each planet level should be encapsulated into its own, separate, state that is independent of all other levels.      

This helps ensure that only appropriate textures and services are utilised for each planet rather than shared across all game areas even when not necessary. It also allows for the grouping of different game areas together into their own state rather than them all being together on the same screen even when they are not related to each other.    

To achieve this each Planet acts as its own screen instance that contains all the state information, services, textures, game areas, and renderer entirely independent of all other planets and their own game areas allowing compartmentalisation and modularity.       
 
The `PlanetScreen` is based upon the `MainGameScreen` with a few key feature changes and QOL tweaks to make generating the different planet screens and their game areas simple whilst also allowing other screens to easily transition around to planets through the `GameStateObserver`.   

# Creating a planet screen:
The creation of a planet screen is designed to be as simple as possible with only two parameters being required to give. These are the `GdxGame` and the name of the planet. The names of planets are outlined inside the screen functionality (`setGameArea`, detailed below) but if the given name is invalid the default base planet will be created instead.

*Note:* Please note that the PlanetScreen still needs to be set as the current screen after its creation.

```java
GdxGame game = new GdxGame(); // Game that is being used (usually passed in as a parameter).
PlanetScreen planet = new PlanetScreen(game, "Earth");
game.setScreen(planet); // Display screen
```

# Generating the next planet:
A key and important feature of navigating the screens for each planet is determining which screen is the next planet in the sequence. In order to facilitate this the `PlanetScreen` has a method that returns the next planet screen for usage called `getNextPlanet()`.

**Note:** This method does not transition into this new planet screen or begin asset loading when called, the screen must be set when required.

```java
GdxGame game = new GdxGame(); // Game that is being used (usually passed in as a parameter).
String planetName = "Earth";
PlanetScreen currentPlanet = new PlanetScreen(game, planetName);
PlanetScreen nextPlanet = currentPlanet.getNextPlanet();
game.setScreen(nextPlanet); // Load in assets, and display screen and primary game area.
```

# Creating planet data from name:
Once a planet screen has been created the given planet name is then used to generate additional data surrounding its state including its game areas and next planet. This is done through a private helper method that outlines the given behaviour based on the name.

*Note:* Only two game areas for planets exist at the moment, Earth and a minimal Earthlike config level, as such this method needs to be extended when new areas are added.

```java
private void setGameArea() {
    TerrainFactory terrainFactory = new TerrainFactory(renderer.getCamera());

    if ("Earth".equals(name)) {
        this.gameArea = new EarthGameArea(terrainFactory, game);
        this.nextPlanetName = "Not Earth";
    } else {
        // Default  
        this.gameArea = new MapGameArea("configs/earthLevelConfig.json", terrainFactory, game);
        this.nextPlanetName = "Earth";
    }
}
```
## Adding a new planet example
Below is an example of two new planets with the name `"Mars"` and `"Jupiter"` which are after `"Earth"` and contains an example `MarsGameArea` and `JupiterGameArea`. So the new chain goes `Earth -> Mars -> Jupiter -> Default`.         
**Note:** `MarsGameArea` and `JupiterGameArea` do not exist and are simply examples of game areas.
```java 
private void setGameArea() {
    TerrainFactory terrainFactory = new TerrainFactory(renderer.getCamera());

    if ("Earth".equals(name)) {
        this.gameArea = new EarthGameArea(terrainFactory, game);
        this.nextPlanetName = "Mars"; // Name of new planet to link to, and where in chain.
   } else if ("Mars".equals(name)) {
        // New planet after Earth (Mars)
        this.gameArea = new MarsGameArea(terrainFactory, game);
        this.nextPlanetName = "Jupiter";
   } else if ("Jupiter".equals(name)) {
        // New planet after Mars (Jupiter)
        this.gameArea = new JupiterGameArea(terrainFactory, game);
        this.nextPlanetName = "Default"; // Make sure to link back into chain somewhere
    } else {
        // Default  
        this.gameArea = new MapGameArea("configs/earthLevelConfig.json", terrainFactory, game);
        this.nextPlanetName = "Earth";
    }
```

# Planet Disposal and Preservation
These planet screens are designed to be stored inside the `GameState` for referral and as such they are not automatically disposed of when a new screen is set and must be manually cleared when they are no longer required so that planets can be transitioned back into without requiring a full recreation of their state.

```java
GdxGame game = new GdxGame(); // Game that is being used (usually passed in as a parameter).
PlanetScreen currentPlanet = new PlanetScreen(game, "Earth);
game.setScreen(currentPlanet); // Load in Earth.

PlanetScreen nextPlanet = currentPlanet.getNextPlanet();
game.setScreen(nextPlanet); // Earth Screen has not been disposed yet.

game.setScreen(currentPlanet); // Can return to Earth and will still be loaded.
game.setScreen(nextPlanet);
currentPlanet.clear(); // Trigger disposal of Earth and its assets.
```

# Transitioning between planets either using the Space Map, return button, or manually whilst storing their state is outlined [here](Planet-Transition).