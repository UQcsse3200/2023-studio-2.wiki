# What are configuration files?
Configuration files are technically made up of two parts, a configuration file (like a .json file) and a configuration class. In the engine we use `FileLoader.readClass` to load a given .json file into its respective configuration class.

A configuration class is very simple to write - as it is simply a public class that has certain public properties that outline the information wanting to be stored in said config file. For example:
```java
public class BaseEntityConfig {
  public String spritePath = "";
  public GridPoint2 position;
  public List<String> requiredTextures = null;
  public Vector2 scale = new Vector2(1,1);

  public BaseEntityConfig() {
    //Add defaults here
  }
}
```
Default values for a config file can either be set when you declare to property or in the constructor. Please note that if you are using `FileLoader.readClass` that the constructor is run *before* it loads the new data into the variables.

```json
{
  "spritePath": "images/oldman_down_1.png"
  "position": {
    "x": 10,
    "y": 10
  }
}
```
Here is an example of what a json file might look like for a `BaseEntityConfig`. Notice that you don't have to define all properties here, and if you don't it will use the default value defined in the class.

# Using configuration files in the game
Configuration files are used in the game to define levels, game areas, and to store all entity data. 

## The `LevelConfig` class 
The `LevelConfig` class is used to store all data pertaining to a specific level. It contains a list of `GameAreaConfig` variables which outline all the different game areas for that level. This should always have atleast 1 area in it but may contain more. For example, a level may have a main game area, a game area for the inside of a cave and a game area for the inside of a shop. An example `LevelConfig` json file could look like:

```json
{
  "gameAreas": [
    {
      INSERT GameAreaConfig JSON HERE
    },
    {
      INSERT GameAreaConfig JSON HERE
    }
  ]
}
```

## The `GameAreaConfig` class
The `GameAreaConfig` class is used to store all static textures, sounds and map information. Additionally, it stores a reference to a `AreaEntityConfig` which stores all the entities to be created in this game area. Any textures that are required for a gamearea to run needs to be listed in either the `texturePaths` or `textureAtlasPaths` arrays. There is additionally a `winConditions` list which allows definition of a set of conditions (currently only `ResourceCondition`) that are required before the player can leave the game area. If this is ommitted from the `GameAreaConfig` class, there will be no restriction on exiting the area. An example `GameAreaConfig` json file could look like:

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
    AREA ENTITY CONFIG JSON
  }
}
```

## The `AreaEntityConfig` class
The `AreaEntityConfig` class is used to store all enemies that exist in a game area. Each type of entity has a unique list relating to its EntityConfig class. All entities should already have a list dedicated to them in the `AreaEntityConfig` class, but if not see the [[adding a new entity type|Creating-Entities-with-Configuration-Files#Creating-and-adding-a-new-Entity]]

```json
{
  "ship": {
  "spritePath": "images/LeftShip.png",
  "position": {
      "x": 35,
      "y": 40
    }
  },
  "enemies": [
    {
      "health": 20,
      "baseAttack": 10,
      "speed": 5,
      "behaviour": "PTE",
      "spritePath": "images/base_enemy.atlas",
      "position": {
        "x": 40,
        "y": 40
      }
    },
    {
      "health": 20,
      "baseAttack": 10,
      "speed": 5,
      "behaviour": "PTE",
      "spritePath": "images/base_enemy.atlas",
      "position": {
        "x": 20,
        "y": 20
      }
    }
  ],
  "extractors": [
    {
      "resource": "Solstite",
      "health": 200,
      "tickRate": 1000,
      "tickSize": 10,
      "position": {
        "x": 20,
        "y": 30
      }
    }
  ],
  "upgradeBench": {
    "position" : {
      "x": 20,
      "y": 40
    }
  }
}
```

## Creating and adding a new Entity

# Using the factories
Currently the factories all should have legacy code - this is able to be used for the rest of sprint 2. As of sprint 3 this will all be deleted in favour of using Config files fully.

The rest of this page is a WIP