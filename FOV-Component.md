# FOV Component Documentation

## Overview

The FOV (Field of View) component is a critical part of the game engine, responsible for detecting enemies within a certain radius of a turret. This documentation provides an in-depth explanation of the FOV component, its purpose, and how to use it effectively in your game.

## Table of Contents

- [Introduction](#introduction)
- [Usage](#usage)
  - [Creating an FOV Component](#creating-an-fov-component)
  - [Updating the FOV Component](#updating-the-fov-component)

## Introduction

The FOV component is used to determine which enemies are within the field of view of a turret. It accomplishes this by checking the distance between the turret and entities which have a TurretTargetableComponent attached. When an enemy enters or exits the field of view, callback functions can be triggered to perform specific actions.

## Usage

### Creating an FOV Component
1. Create an instance of the FOV component, specifying the radius and callback functions for entering and exiting the FOV.

```java
FOVComponent fovComponent = new FOVComponent(radius, this::onEnterFOV, this::onExitFOV);
```

2. Attach the FOV component to the turret entity.
```java
turretEntity.addComponent(fovComponent);
```
3. Set TargetableEntity for enemies
``` java
// Create a TurretTargetableComponent 
TurretTargetableComponent turretTargetableComponent = new TargetableEntityComponent();

// Create entity to target
Entity targetingEntity = new Entity();

// Add component to entity
targetingEntity.addComponent(turretTargetableComponent);
```
### Updating the FOV Component
```java
fovComponent.update();
```
## Example
```java
// Create an FOV component with a radius of 5 units
FOVComponent fovComponent = new FOVComponent(5.0f, this::onEnterFOV, this::onExitFOV);

// Attach the FOV component to a turret entity
turretEntity.addComponent(fovComponent);

// Update the FOV component within the game loop
while (gameIsRunning) {
    fovComponent.update();
    // Other game logic here
}
```