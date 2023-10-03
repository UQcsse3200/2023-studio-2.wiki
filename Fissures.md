# Fissure
```Fissure``` is a subclass of ```PlaceableEntity```. It is a special type of PlaceableEntity that cannot be unlocked, but is instead spawned as part of the level initialization (and can be initialized in the config files). These utilize the [particle component](https://github.com/UQcsse3200/2023-studio-2/wiki/Particle-Effects) to produce flashy effects indicating their produced resource.

Fissures are used to control the placement locations of extractors, and determine the resource produced by extractors based on their stored resource.

## Initialization
A fissure can be added to fissures.json with the following format:
```json
    {
      class: com.csse3200.game.entities.configs.FissureConfig,
      "resource": "Durasteel",
      "position": {
        "x": 46,
        "y": 34
      }
    }
```

## Effects
Below are the currently available effects, based on the chosen resource:
| Solstite | Nebulite | Durasteel |
|:---:|:---:|:---:|
| <img src="https://github.com/UQcsse3200/2023-studio-2/assets/20262666/a8c123dc-8a28-4e7a-bd26-288906280a43" width="200"> | <img src="https://github.com/UQcsse3200/2023-studio-2/assets/20262666/0fce34ad-20cb-4e89-8021-63fd8361109e" width="200"> | <img src="https://github.com/UQcsse3200/2023-studio-2/assets/20262666/db3507be-2fcd-42a6-b98f-87bc5ef139d6" width="200"> |
