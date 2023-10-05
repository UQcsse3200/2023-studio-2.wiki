# Description

**The Ball** is the core entity of this game as it bounces of the surface and **the slider** to destroy **the bricks** and one all **the bricks** are destroyed using **the bal**l the game ends.

Once you press `⎵`, the game will start and **the ball** will be off **the slider**.

## Design of the ball

<img width="100" alt="CameraBasic" src="https://github.com/UQcsse3200/2023-studio-2/assets/72340265/e8aaa82e-ee96-4dc3-90d5-e900f40a3cea">

## BallFactory

### Entity Creation
 
```Java
 public static Entity createMinigameBall() {
        InputComponent inputComponent =
                ServiceLocator.getInputService().getInputFactory().createForBall();

        Entity ball =
                new Entity()
                        .addComponent(new TextureRenderComponent("images/minigame/Ball.png"))
                        .addComponent(inputComponent)
                        .addComponent(new PhysicsComponent());

        ball.setEntityType("ball");
        return ball;
}
```
### Key components defining its behaviour

- `TextureRenderComponent` : Handles the rendering of the ball's visual representation.
- `PhysicsComponent` : Provides the necessary physics properties to handle collision and placement.
- `inputComponent` : Specifies the keys or the input required for the movement of the ball.

## Spawning Ball

```Java 
  private Entity spawnBall()
    {
        Entity newBall = BallFactory.createMinigameBall();
        spawnEntityAt(newBall, BALL_SPAWN, true, true);
        targetables.add(newBall);
        ball = newBall;
        return newBall;
    }
```
 
