# **Wall (Game Entity)**

The `Wall` class is a component of the game's entities. It is responsible for creating and managing wall entities which can be placed/upgraded/removed in the game environment.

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

