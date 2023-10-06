# Sprint 1

## Player Guide
The player can do basic movements with the ship using the arrow keys as follows: <br>

`D` and `→` -- Move Right <br>
`A` and `←` -- Move Left <br>
`W` and `↑` -- Move Up <br>
`A` and `↓`-- Move Down <br>

## Code Documentation

The `spawnAsteroids` method is used to spawn an asteroid in the obstacle minigame:

1. **Position**: A `GridPoint2` object, `posAs`, is set to coordinates `(22, 10)`.
2. **Asteroid Creation**: The `ObstacleFactory.createAsteroid` method creates an asteroid of size `ASTEROID_SIZE` for both width and height.
3. **Spawning**: The `spawnEntityAt` method is called to place the created asteroid at the `posAs` position with two boolean flags set to `false`.

In essence, when invoked, the method spawns an asteroid of a certain size at coordinates `(22, 10)`.

```Java
private void spawnAsteroids() {
//Extra Spicy Asteroids
GridPoint2 posAs = new GridPoint2(22, 10);
spawnEntityAt(ObstacleFactory.createAsteroid(ASTEROID_SIZE,ASTEROID_SIZE), posAs, false, false);
}
```
The `spawnStaticAsteroidsRight` method spawns a specified number (`n`) of static asteroids in a horizontal line to the right:

1. **Base Case**: If `n` is 0 or negative, the method exits.
2. **Asteroid Creation**: An asteroid of size `STATIC_ASTEROID_SIZE` is spawned at the given `pos`.
3. **Position Update**: The x-coordinate of `pos` is incremented by 1 for the next asteroid.
4. **Recursion**: The method calls itself to spawn the next asteroid to the right, decreasing the count (`n`) by 1. 

In essence, it places `n` static asteroids in a straight line to the right of the provided starting position.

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
The `spawnGoal` method creates and places the obstacle minigame goal, resembling a wormhole:

1. **Position**: Sets the goal's location to coordinates `(24,10)`.
2. **Goal Creation**: Uses the `ObstacleFactory` to create a game goal of size `WORMHOLE_SIZE` and spawns it at the defined position.

Simply put, it spawns a game goal (like a wormhole) at coordinates `(24,10)`.

```Java
private void spawnGoal(){
        GridPoint2 position = new GridPoint2(24,10);
        spawnEntityAt(
        ObstacleFactory.createObstacleGameGoal(WORMHOLE_SIZE,WORMHOLE_SIZE), position,false,false);
}
```
The `spawnShip` method does the following:

1. **Ship Creation**: Creates a new ship using `ShipFactory`.
2. **Spawning**: Places the ship at the location defined by `SHIP_SPAWN` with two `true` flags.
3. **Adding to List**: Adds the created ship to the `targetables` list.

In essence, it creates a ship, spawns it at a specific location, and adds it to a targetable entities list.

```Java
private void spawnShip(){
        Entity newShip = ShipFactory.createShip();
        spawnEntityAt(newShip, SHIP_SPAWN, true, true);
        targetables.add(newShip);
}
```
**Camera Movement** - Uses setPosition() function of the Entity Class in render() 
<br>
<img width="824" alt="CameraBasic" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/d5eb2198-241f-4339-a373-67e47e0b0bb1">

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

