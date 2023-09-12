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
The `LevelConfig` class is used to store all data pertaining to a specific level. It contains a list of `GameAreaConfig` variables which outline all the different game areas for that level. This should always have atleast 1 area in it but may contain more. For example, a level may have a main game area, a game area for the inside of a cave and a game area for the inside of a shop.

## The `GameAreaConfig` class


## The `AreaEntityConfig` class

## Creating and adding a new Entity

# Using the factories
Currently the factories all should have legacy code - this is able to be used for the rest of sprint 2. As of sprint 3 this will all be deleted in favour of using Config files fully.

The rest of this page is a WIP