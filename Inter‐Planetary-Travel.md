Class PlanetTravel manages the progress of travelling between planets and spawns the minigames for each round, updating the state of the game.
### Warning
this implementation is not complete since no information about class Planet (Map Team responsible), may need to modify in the future. This is the basic ideas.

### Usage
### 1. Import the PlanetTravel
Import the `PlanetTravel` class into your Java project:
```java
import com.csse3200.game.services.PlanetTravel;
```

### 2. Initialization:
To create an instance of `PlanetTravel`, register it with the service locator:

```java
PlanetTravel planetTravel = new PlanetTravel();
ServiceLocator.registerPlanetTravelService(planetTravel);
```

### 3. Travel to new planet and update the game state:
Since the planet class has not been implemented, so it is assume the next planet is used as a parameter.
```java
planetTravel.moveToNextPlanet(planet)
```

 