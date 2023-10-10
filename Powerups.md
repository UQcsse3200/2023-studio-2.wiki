# Overview
[Powerups](https://github.com/UQcsse3200/2023-studio-2/issues/20) create a more fun and engaging experience by granting the user enhanced abilities, each with a unique duration and effect. Powerups are commonly found in random locations within the map and can be picked up with the 'F' key.


# Design
Powerup assets were sourced from a [free asset pack](https://merchant-shade.itch.io/16x16-mixed-rpg-icons) and were selected as they are aesthetic, simple, and easy to create more. Additionally, the 16x16 pixel layout fits the overall [Game Design](https://github.com/UQcsse3200/2023-studio-2/wiki/Game-Design-Document-%E2%80%90-Studio-2-Escaping-Earth) objective.

![tile011_scaled_9x_pngcrushed](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/df3b4c00-ebd7-4b37-845b-debcbfc363b5)
![tile018_scaled_9x_pngcrushed](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/e7767dd0-d949-42d8-bc2a-1b8fcd3ef168)
<img width="131" alt="268500888-827319a5-fdb4-41c2-a584-61a74d727474" src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/0bdeea79-17f3-43be-8963-a64c37c55365">
<img width="145" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/140563158/10ed0a65-ab9d-488b-ab4e-f9a1d602cc7c">
<img width="135" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/140563158/4f13da69-b7e1-4c6e-a091-57ae67ae3ad1">
<img width="131" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/140563158/3c3411ed-c2b7-45e6-a610-d2d98a588b59">
<img width="122" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/140563158/749cc503-8754-44b8-84c2-62128482659b">

## 
# Gameplay

When a player approaches a powerup and presses the `F` key, the following effects will apply:

### Base Powerups

Base powerups are only obtainable by picking them up when they are dropped after defeating an enemy.

<img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/383e0305-de28-451d-8bfa-11e8bd93118a" width=2.5% height=2.5%>`Health Powerup:` Restores the player to total health.

<img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/88120f1c-6c0a-4e69-a43b-ca95a751b814" width=2.5% height=2.5%>`Movement Powerup:` Increases the player's default movement speed by **66%** for **1.5** seconds.

### Craftable Powerups

These powerups provide an advancement to the gameplay whcih can only be obtained by crafting them in the laboratory done by your companion.

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/powerups/extra_life.png" width=2.5% height=2.5%>`Extra Life Powerup:` Increases the number of players' lives by 1, unless the number of players lives is already 4 (max amount allowed).

Required Materials:

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/383e0305-de28-451d-8bfa-11e8bd93118a" width=2.5% height=2.5%>`Health Powerup:` 4

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/powerups/double_cross.png" width=2.5% height=2.5%>`Double Cross:` Picks a random enemy to fight for the player for 12 seconds.

Required Materials:

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/383e0305-de28-451d-8bfa-11e8bd93118a" width=2.5% height=2.5%>`Health Powerup:` 2

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/88120f1c-6c0a-4e69-a43b-ca95a751b814" width=2.5% height=2.5%>`Movement Powerup:` 2

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/powerups/double_damage.png" width=2.5% height=2.5%>`Double Damage:` Doubles damage dealt by the player for 12 seconds.

Required Materials:

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/88120f1c-6c0a-4e69-a43b-ca95a751b814" width=2.5% height=2.5%>`Movement Powerup:` 4

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/powerups/snap.png" width=2.5% height=2.5%>`Snap:` Eliminates half of the enemies present on the map.

Required Materials:

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/383e0305-de28-451d-8bfa-11e8bd93118a" width=2.5% height=2.5%>`Health Powerup:` 4

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/88120f1c-6c0a-4e69-a43b-ca95a751b814" width=2.5% height=2.5%>`Movement Powerup:` 4

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/powerups/temp_immunity.png" width=2.5% height=2.5%>`Immunity:` Grants player immunity from any damage for 6 seconds.

Required Materials:

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/383e0305-de28-451d-8bfa-11e8bd93118a" width=2.5% height=2.5%>`Health Powerup:` 3

- <img src="https://github.com/UQcsse3200/2023-studio-2/assets/94519823/88120f1c-6c0a-4e69-a43b-ca95a751b814" width=2.5% height=2.5%>`Movement Powerup:` 2

## Crafting

Crafting is a feature that allows the player to access craftable powerups that are more advanced and used further into the gameplay.

# Usage

## Initialisation:
1. Initialise a new `PowerupComponent`
2. Specify the type of powerup and PhysicsLayer.
3. Apply the powerup to the entity.

Example:
```java
PowerupComponent powerup = new PowerupComponent(PowerupType._POWERUP_TYPE_, PhysicsLayer._PHYSICS_LAYER_);
Entity entity = new Entity();  // typically the player entity
powerup.applyEffect(entity);
```

Powerups can be treated as regular [Entities](https://github.com/UQcsse3200/2023-studio-2/wiki/Entities) and therefore have **Components** as well as a **scale** and **position** within the game world ([See Entities](https://github.com/UQcsse3200/2023-studio-2/wiki/Entities) for more details). All created Powerups are automatically registered with the `EntityService` and can be found in an array with the following call:
```java 
ServiceLocator.getEntityService().getEntitiesByComponent(PowerupComponent.class);
```

## **Example - Spawning Powerups**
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

# Iteration
Initially, powerups were applied on collision with the player; however, to allow for a more engaging experience with other teams' future implementations, such as mini-games or enemy death drops, an `InteractableComponent` was created in collaboration with Team 5 to allow a powerup ```applyEffect()``` to be run as the player presses a key (F).

This integration is essential as, in the future, it will provide the player more visual feedback on completing a mini-game or killing an enemy - as previously, the powerup would be instantly picked up and likely unnoticed by the player.

# Testing plan
Powerups have been tested in accordance with the [Powerups Testing Plan](https://github.com/UQcsse3200/2023-studio-2/wiki/Powerups-Testing-Plan)

# Class interaction / UML Diagrams
![uml (1)](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/78c0e8c8-ca8d-4b2d-8c12-904001efaa4b)
_To enlarge: Right click -> Open image in new tab_

