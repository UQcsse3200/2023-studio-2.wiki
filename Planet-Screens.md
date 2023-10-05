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

If the name of the next planet is known then it can be directly created using its name without using a reference to the previous planet screen
```java
GdxGame game = new GdxGame(); // Game that is being used (usually passed in as a parameter).
String nextPlanetName = "Verdant Oasis";
PlanetScreen nextPlanet = new PlanetScreen(game, nextPlanetName);
game.setScreen(nextPlanet); // Load in assets, and display screen and primary game area.
```

# Creating planet data from name:
Once a planet screen has been created the given planet name is then used to generate additional data surrounding its state including its game areas and next planet. This is done through a private helper method that outlines the given behaviour based on the name.

Each planet screen has support for multiple game areas to make up a planet being the `"primary"` and optional addition ones.

**Note:** Each Planet must have a `primary` game area to act a the first initial screen unless explicitly changed.   
Multiple helper functions have been created to aid in the process of game area creation to simplify usage.

```java
private void generateGameAreas() {
    if ("Earth".equals(name)) {
        this.nextPlanetName = "Not Earth"; 
        generateGameArea("primary", "levels/earth/main-area"); // Use helper method to create areas
    } else {
        // Default
        this.nextPlanetName = "Earth";
        generateGameArea("primary", "levels/earth/main-area");
    }
}
```

Provided helper method to create a new game area for a planet.
```java
private void generateGameArea(String name, String configPath) {
    TerrainFactory terrainFactory = new TerrainFactory(renderer.getCamera());
    this.allGameAreas.put(name, new MapGameArea(configPath, terrainFactory, game));
}
```

## Adding a new planet example

The setup of a new planet and its corresponding game areas is quite simple merely requiring the `generateGameAreas()` lookup method to be extended to insert additional planets into the chain using the helper generation method.

Below is an example of two new planets with the name `"Mars"` and `"Jupiter"` which are after `"Earth"` and contain example configuration files and multiple corresponding game areas. So the new chain goes `Earth -> Mars -> Jupiter -> Default`. 
        
**Note:** Mars and Jupiter config files do not exist and are simply examples of usage.   

```java 
private void generateGameAreas() {
    if ("Earth".equals(name)) {
        this.nextPlanetName = "Mars"; // Name of new planet to link to, and where in chain.
        generateGameArea("primary", "levels/earth/main-area"); // Use helper method to create areas
    } else if ("Mars".equals(name)) {
        this.nextPlanetName = "Jupiter";
        generateGameArea("primary", "levels/mars/main-area");
        generateGameArea("cave", "levels/mars/cave-area");
    } else if ("Jupiter".equals(name)) {
        this.nextPlanetName = "Default"; // Make sure to link back into chain somewhere
        generateGameArea("primary", "levels/jupiter/main-area");
        generateGameArea("mountain-1", "levels/jupiter/mountain1-area");
        generateGameArea("mountain-2", "levels/jupiter/mountain2-area");
    } else {
        // Default
        this.nextPlanetName = "Earth";
        generateGameArea("primary", "levels/earth/main-area");
    }
}
```

## Changing displayed game area
The switching of the current displayed GameArea is a simple feat simply requiring a method call to the new areas name on the PlanetScreen.     

### Defined Planet
Below is an example of doing this for a created planet screen that represents to example planet Mars:

```java 
GdxGame game = new GdxGame(); // Game that is being used (usually passed in as a parameter).
String planetName = "Mars";
PlanetScreen currentPlanet = new PlanetScreen(game, planetName);
currentPlanet.setCurrentArea("cave");
```

### `GameState` Planet
Below is an example of doing this for the current planet loaded into the `GameState` that contains a second game area called caves:    
**Note:** Planet Screens and their game state information is expanded further below and [here](Planet-Transition).
```java
PlanetScreen currentPlanet = (PlanetScreen) ServiceLocator.getGameStateObserverService().getStateData("currentPlanet");
currentPlanet.setCurrentArea("cave");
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