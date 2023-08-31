# Sprint 1

## Introduction
The obstacle minigame feature is implemented in the game as an immersive experience for the player to solve problems when exiting one planet to another (i.e. transitioning from one map to another map). The obstacle minigame, at its core, is a short time-based minigame where the player must navigate their spaceship along a maze and figure their way out to the exit point which is represented in the form of a wormhole in the map.

## Members
> Anshul Dadhwal (@AnshulDadhwal) <br>
> Arsh Upadhyaya (@mr-popo123) <br>
> Manpreet Singh (@Manpreetingh) <br>
> Zhen Feng (@Foref)

***
## Player Guide
The player can do basic movements with the ship using the arrow keys as follows: <br>

`D` and `→` -- Move Right <br>
`A` and `←` -- Move Left <br>
`W` and `↑` -- Move Up <br>
`A` and `↓`-- Move Down <br>

***
## Code Documentation

Method for creating asteroids

```Java
private void spawnAsteroids() {
//Extra Spicy Asteroids
GridPoint2 posAs = new GridPoint2(22, 10);
spawnEntityAt(ObstacleFactory.createAsteroid(ASTEROID_SIZE,ASTEROID_SIZE), posAs, false, false);
}
```
Method for spawning asteroids to the right recursively

```Java
private void spawnStaticAsteroidsRight(int n, GridPoint2 pos){
        if (n <= 0) {
            return;
        }

        spawnEntityAt(
                ObstacleFactory.createStaticAsteroid(STATIC_ASTEROID_SIZE, STATIC_ASTEROID_SIZE), pos, false, false);

        // Increment the position for the next asteroid
        pos.x += 1;
        pos.y += 0;
        spawnStaticAsteroidsRight(n - 1, pos); // Recursive call
}
```
Method for spawning exit point

```Java
private void spawnGoal(){
        GridPoint2 position = new GridPoint2(24,10);
        spawnEntityAt(
        ObstacleFactory.createObstacleGameGoal(WORMHOLE_SIZE,WORMHOLE_SIZE), position,false,false);
}
```
Method for spawning ship

```Java
private void spawnShip(){
        Entity newShip = ShipFactory.createShip();
        spawnEntityAt(newShip, SHIP_SPAWN, true, true);
        targetables.add(newShip);
}
```
***

## Assets/Design Decisions
### Design of Spaceship 
We collaborated with Team 5 for the design of this ship and agreed on the ship design given below:

![mainship03-2](https://github.com/UQcsse3200/2023-studio-2/assets/72340265/bf09103b-d88c-42c6-8101-a457ef2973e7)

### Design of Asteroids

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/meteor.png" alt="Asteroids" width="200"/>

### Design of Wormhole

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/wormhole.jpg" alt="Wormhole" width="200"/>

### Design of Map tile

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/SpaceMiniGameBackground.png" alt="Map" width="200"/>

### Design of Enemy

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/obstacle-enemy.png" alt="Obstacle-Enemy" width="200"/>

### Camera Movement
<img width="824" alt="CameraBasic" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/d5eb2198-241f-4339-a373-67e47e0b0bb1">

* Uses setPosition() function of the Entity Class in render()

***
## UML Diagram


