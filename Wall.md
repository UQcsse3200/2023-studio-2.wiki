# **Wall (Game Entity)**

The `Wall` class is a placeable entity within the game. It is responsible for creating and managing wall entities which can be placed/upgraded/removed in the game environment. It blocks players and other entities from walking through but maintains sightline for enemies so enemies will try and break it if they are targeting an entity on the other side. There are currently two variants of walls, Dirt and Stone walls.

# Usage
## Placing
Players can place a dirt wall by left clicking anywhere within the game map. A wall must be placed on an even tile to make it easier to place walls in line with each other. Placing a wall will consume 2 unobtanium.

## Upgrading
Players can upgrade a wall by left clicking on it. Currently there are two wall variants, dirt and stone. If you left-click on a dirt wall it will be replaced with a stone wall. If you left click on a stone wall, nothing will happen since there is no higher tier. Upgrading a wall will consume 2 unobtanium.

## Destroying
Players can destroy a wall by right-clicking on its location. This will immediately destroy the wall and return 2 unobtanium to the player.

## Healing
Players can heal a wall by left-clicking on a damaged wall. The health of each wall will show up when a player is nearby.

# Class
The wall class inherits the Entity class and uses the following components.
- PhysicsComponent - necessary to provide the wall collision.
- CollidorComponent - provides the wall with it's collision.
- CombatStatsComponent - provides the health of the wall.
- HealthBarComponent - provides a health bar popup for the wall.
- JoinableComponent - allows neighbouring walls to alter the texture and collision box of the wall.

## **Importing Wall Class:**

```java
com.csse3200.game.entities.buildables.Wall
```

## **Purpose:**
The purpose of the `Wall` class is to spawn and manage individual wall entities within the game world.
Walls are objects that occupy a single tile on the map and connect to each other when placed adjacent to each other.
The wall has different health based on level ie. 'basic', 'intermediate'

**Health**
The health and wall type can be changed in 'configs/wall.json'.

## **Usage**
```java 
entity.getEvents().addListener("place", this::placeOrUpgradeWall);
```
where placeOrUpgrade places the wall and upgrades it.

## **Wall Type**
Wall type is returned using `GetWallType()`.

