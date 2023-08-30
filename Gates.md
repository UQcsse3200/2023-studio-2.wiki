# **Gates (Game Entity)**

The `Gate` class is a component of the game's entities. It is responsible for creating and managing gate entities which can be placed/opened/removed in the game environment.

## **Importing Gate Class:**

```java
com.csse3200.game.entities.buildables.Gate
```

## **Purpose:**
The purpose of the `Gate` class is to spawn and manage individual Gate entities within the game world.
Gate are objects that occupy a single tile on the map and connect to walls when placed adjacent to each other.
The gate has different health based on level ie. 'gate_closed'-200, 'gate_open'-0

**Health**
The health and gate type can be changed in 'configs/gate.json'.

## **Usage**
```java 
addComponent(new ProximityActivationComponent(1.5f, player, this::openGate, this::closeGate));
```
where `openGate` opens the gate, and `closeGate` closes the gate.

## **Gate Open**
Gate opens using the `ProximityActivationComponent` which opens the gate when player is near and closes it when the player moves away