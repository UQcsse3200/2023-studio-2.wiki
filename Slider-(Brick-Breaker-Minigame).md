# Description

The Slider in the BrickBreaker Mini-game plays an important role as **the ball** is required to touch this particular entity to bounce back, preventing **the ball** from leaving the game area I.e. the game will end as soon as the ball will go beyond the Slider.

It plays a role of a surface (like the boundary of our game) that allows the ball to be reverted back to its task of destroying all **the Bricks** in the game.

## Design of the Slider
 
<img width="300" alt="CameraBasic" src="https://github.com/UQcsse3200/2023-studio-2/assets/72340265/cf8ca092-67fd-4241-99a4-5ba93c15685d">

## Key Bindings for the Slider

`D` and `→` -- Move Right <br>
`A` and `←` -- Move Left <br>

## SliderFactory 

### Entity Creation 

```Java 
public static Entity createSlider() {
        InputComponent inputComponent =
                ServiceLocator.getInputService().getInputFactory().createForSlider();
        Entity slider =
                new Entity()
                        .addComponent(new TextureRenderComponent("images/brick-game/Slider.png"))
                        .addComponent(new PhysicsComponent())
                        .addComponent(new HitboxComponent().setLayer(PhysicsLayer.SLIDER))
                        .addComponent(inputComponent);
        slider.setEntityType("slider");
        return slider;
    }
```

### Key components defining its behaviour

- `TextureRenderComponent` : Handles the rendering of the slider's visual representation.
- `PhysicsComponent` : Provides the necessary physics properties to handle collision and placement.
- `HitboxComponent` : Specifies the hitbox layer, ensuring collision detection.
- `inputComponent` : Specifies the keys or the input required for the movement of the Slider.


## SliderConfigs

**Acceleration of the slider** is determined in this .json file.

```json
{
  "acceleration": 1,
  "spritePath": "images/brick-game/Slider.png"
}
```

## Spawning Slider


```Java
private Entity spawnSlider()
    {
        Entity newSlider = SliderFactory.createSlider();
        spawnEntityAt(newSlider, SLIDER_SPAWN, true, true);
        targetables.add(newSlider);
        slider = newSlider;
        return newSlider;
    }
```




