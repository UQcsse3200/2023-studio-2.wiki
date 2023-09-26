# Loading Configuration classes
To load data for a new game area it is best to use mapConfigLoader. This class allows for loading into a gameAreaConfig from both a directory and file.
The levelConfig is currently not implemented - but this wiki will be updated when it is.

## Loading from directory
Using directories for loading game levels and maps make improve debugging, flexibility and readability! Instead of using a single file to store a whole level, a level is broken into its game areas. Each game area has a `main.json` file and a folder of entities. The `main.json` file is used to outline required textures, sounds, map layouts and win conditions. The entities folder contains a group of `.json` files that outline all the entities to be spawned in the given mapGameArea.
```
assets/levels
└─── earth
│   └─── main-area
│   |   │    main.json
│   |   └─── entities
│   |       │    player.json
│   |       │    ship.json
│   |       │    ...
│   └─── hidden-area
│       │    main.json
│       └─── entities
│           │    player.json
│           │    spawners.json
│           │    ...
└─── moon
    └─── main-area
        |    ...
```

In each game area, the `.json` files contained are quite simple. The main.json file is laid out as below:
```json
{
  "texturePaths": [
    REQUIRED TEXTURE PATH,
    REQUIRED TEXTURE PATH
  ],
  "textureAtlasPaths": [
    REQUIRED TEXTURE ATLAS PATH,
    REQUIRED TEXTURE ATLAS PATH
  ],
  "soundPaths": [
    REQUIRED SOUND PATH,
    REQUIRED SOUND PATH
  ],
  "backgroundMusicPath": "sounds/BackgroundMusic.wav",

  "mapName": "Planet Earth",
  "terrainPath": "map/base.tmx",
  "winConditions": [
    {
      "resource": "Solstite",
      "threshold": 100
    }
  ]
}
```
While each entity's `.json` file is laid out as below:
```json
{
  "entityType": CONFIG_CLASS_NAME,
  "entities": [
    {
      class: com.csse3200.game.entities.configs.CONFIG_CLASS_NAME,
      CONFIG_INFO
    },
    {
      MORE ENTITIES OF SAME CONFIG CLASS
    }
  ]
}
```
For example:
```json
{
  "entityType": "ExtractorConfig",
  "entities": [
    {
      class: com.csse3200.game.entities.configs.ExtractorConfig,
      "resource": "Solstite",
      "health": 200,
      "tickRate": 1000,
      "tickSize": 10,
      "position": {
        "x": 20,
        "y": 30
      }
    },
    {
      class: com.csse3200.game.entities.configs.ExtractorConfig,
      "resource": "Solstite",
      "health": 200,
      "tickRate": 1000,
      "tickSize": 10,
      "position": {
        "x": 20,
        "y": 30
      }
    }
  ]
}
```
**NOTE:** It is necessary that each object in the entities list has its class defined. Additionally, if only 1 entity is needing to be defined, it should still be within a list.

## Loading from single file
Loading from a single file is generally not encouraged. As it increases complexity for a single file and is hard to debug - but in general it is just the combination of all the seperate files into a single .json file.
```json
{
  "texturePaths": [
    REQUIRED TEXTURE PATH,
    REQUIRED TEXTURE PATH
  ],
  "textureAtlasPaths": [
    REQUIRED TEXTURE ATLAS PATH,
    REQUIRED TEXTURE ATLAS PATH
  ],
  "soundPaths": [
    REQUIRED SOUND PATH,
    REQUIRED SOUND PATH
  ],
  "backgroundMusicPath": "sounds/BackgroundMusic.wav",

  "mapName": "Planet Earth",
  "terrainPath": "map/base.tmx",
  "winConditions": [
    {
      "resource": "Solstite",
      "threshold": 100
    }
  ],
  "playerSpawn": {
    "x": 10,
    "y": 10
  },
  "areaEntityConfig": {
    "PlayerConfig": [
      {
        class: com.csse3200.game.entities.configs.PlayerConfig,
        "position": {
          "x": 10,
          "y": 40
        },
        "health": 100,
        "baseAttack": 10,
        "attackMultiplier": 1,
        "isImmune": false,
        "spritePath": "images/player/player.atlas"
      }
    ], 
    "ExtractorConfig": [
      {
        class: com.csse3200.game.entities.configs.ExtractorConfig,
        "resource": "Solstite",
        "health": 200,
        "tickRate": 1000,
        "tickSize": 10,
        "position": {
          "x": 20,
          "y": 30
        }
      },
      {
        class: com.csse3200.game.entities.configs.ExtractorConfig,
        "resource": "Solstite",
        "health": 200,
        "tickRate": 1000,
        "tickSize": 10,
        "position": {
          "x": 30,
          "y": 30
        }
      }
    ]
  }
}
```