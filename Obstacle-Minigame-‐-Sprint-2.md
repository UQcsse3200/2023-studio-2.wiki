# Sprint 2

## Player Guide
The player can do basic movements with the ship using the arrow keys as follows: <br>

`D` and `→` -- Move Right <br>
`A` and `←` -- Move Left <br>
`W` and `↑` -- Move Up <br>
`A` and `↓`-- Move Down <br>
`B` -- Brake (Adds linear damping and stops the ship) <br>
`V` -- Deactivate Brake <br>

## Assets/Design Decisions
### Design of Wormhole

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/wormhole.jpg" alt="Wormhole" width="200"/>

### Design of Map tile

<img src="https://github.com/UQcsse3200/2023-studio-2/blob/main/source/core/assets/images/SpaceMiniGameBackground.png" alt="Map" width="200"/>


## Code Documentation

Method for spaceship movement animation transformation, determine current spaceship velocity and change spaceship sprite
orientation based on velocity.

```Java
void playAnimation(Vector2 direction) {
        double currentOrientation = Vector2Utils.angleTo(direction);

        if (currentOrientation == up) {
            //
            animator.startAnimation("Ship_UpStill");
        } else if (currentOrientation == down) {
            //
            animator.startAnimation("Ship_DownStill");
        } else if (currentOrientation == right) {
            //
            animator.startAnimation("Ship_RightStill");
        } else if (currentOrientation == left || currentOrientation == left2) {
            //
            animator.startAnimation("Ship_LeftStill");
        } else if (currentOrientation < 90 && currentOrientation > 0) {
            //
            animator.startAnimation("Ship_RightUp");
        } else if (currentOrientation > 90 && currentOrientation < 180) {
            //
            animator.startAnimation("Ship_LeftUp");
        } else if (currentOrientation > -180 && currentOrientation < -90) {
            //
            animator.startAnimation("Ship_LeftDown");
        } else if (currentOrientation > -90 && currentOrientation < 0) {
            //
            animator.startAnimation("Ship_RightDown");
        }


}
```

Method for creating asteroids randomly across the map

```Java
private void spawnAsteroids() {
        GridPoint2 minPos = new GridPoint2(1, 1);
        GridPoint2 maxPos = terrain.getMapBounds(0).sub(2, 2);
        for (int i = 0; i < NUM_ASTEROIDS; i++) {
            GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
            Entity asteroid = ObstacleFactory.createAsteroid(ASTEROID_SIZE,ASTEROID_SIZE);
            spawnEntityAt(asteroid, randomPos, false, false);
        }
}
```

Method for setting camera boundaries of the game

```Java
private void followShip() {
        float maxX = 59 * 1f - renderer.getCamera().getCamera().viewportWidth * 0.5f;
        float maxY = 29 * 1f - renderer.getCamera().getCamera().viewportHeight * 0.5f;
        float cameraX = Math.min(maxX, Math.max(renderer.getCamera().getCamera().viewportWidth * 0.5f, ship.getPosition().x));
        float cameraY = Math.min(maxY, Math.max(renderer.getCamera().getCamera().viewportHeight * 0.5f, ship.getPosition().y));
        renderer.getCamera().getEntity().setPosition(cameraX, cameraY);
}
```

Method for calculating the distance between two entities

```Java
public static float calculateDistance(Entity entity1, Entity entity2) {
        // Get the center positions of both entities
        Vector2 position1 = entity1.getCenterPosition();
        Vector2 position2 = entity2.getCenterPosition();

        // Calculate the distance between the two positions
        float distance = position1.dst(position2);

        return distance;
}
```

Method for displaying distance on the map

```Java
public void updateDistanceUI(float distance) {
        CharSequence text = String.format("Distance: %.2f", distance);
        distanceLabel.setText(text);
}
```
Method for exiting from the minigame to main screen

```Java
public void Exitonc(float d)
    {
        if(d < 1.0) {
            game.setScreen(GdxGame.ScreenType.MAIN_MENU);
        }
}
```
