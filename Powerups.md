# Overview
[Powerups](https://github.com/UQcsse3200/2023-studio-2/issues/20) create a more fun and engaging experience by granting the user enhanced abilities, each with a unique duration and effect. Powerups are commonly found in random locations within the map, but may also drop from defeating enemies or completing minigames.

# Types

`Health Powerup:`  Restores the player to full health.

`Movement Powerup:` Temporarily increase the player's default movement speed by a fixed amount.

# Usage

Powerups can be treated as regular [Entities](https://github.com/UQcsse3200/2023-studio-2/wiki/Entities) and therefore have **Components** as well as a **scale** and **position** within the game world ([See Entities](https://github.com/UQcsse3200/2023-studio-2/wiki/Entities) for more details). All created Powerups are automatically registered with the `EntityService` and can be found in an array with the following call:
```java 
ServiceLocator.getEntityService().getEntitiesByComponent(PowerupComponent.class);
```

### **Example - Spawning Powerups**
```java
private void spawnPowerups() {
    // Choose two random locations within the game map
    GridPoint2 minPos = new GridPoint2(0, 0);
    GridPoint2 maxPos = terrain.getMapBounds(0).sub(2, 2);
    GridPoint2 healthPosition = RandomUtils.random(minPos, maxPos);
    GridPoint2 speedPosition = RandomUtils.random(minPos, maxPos);

    // Create a health and speed powerup
    Entity healthPowerup = PowerupFactory.createHealthPowerup();
    Entity speedPowerup = PowerupFactory.createSpeedPowerup();

    // Spawn the created powerups at the two random locations
    spawnEntityAt(healthPowerup, healthPosition, true, false);
    spawnEntityAt(speedPowerup, speedPosition, true, false);
  }
```

