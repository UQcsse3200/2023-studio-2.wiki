See also [Components](./Components), [Tool](./Tool)

The structure tool picker is a UI component which can be used to select a structure tool. When a structure tool is selected, it can perform an interaction at a given grid position within the map. Available tools are defined within the `structure_tools.json` config file and must have a corresponding class inheriting from `Tool`.

Tools can be given a required level which will prevent it being shown as an option unless the `StructureToolPicker`'s level is greater than or equal to the tools level. This can be defined within the [config file](#config) and allows for progression through the game.
# Usage
**PREREQUISITE:** you must have created a config file names `structure_tools.json` within the `assets/configs` directory. To learn more about this config file, read [this section](#config).

First, add the following to your import list:
```java
import com.csse3200.game.components.structures.StructureToolPicker;
```

Now you can instantiate a new `StructureToolPicker` as follows:
```java
var structureToolPicker = new StructureToolPicker();
```

You can now add this component to an entity. Please note that the entity this component is added to will be passed to the interact function of each tool.
```java
var player = new Entity();

player.addComponent(structureToolPicker);
```

Register your entity with the entity service.
```java
ServiceLocator.getEntityService().registerEntity(player);
```

To show the UI to the player, call `structureToolPicker.show()`, and to hide the UI, call `structureToolPicker.hide()`. You can also check whether the UI is visible by called `structureToolPicker.isVisible()`.

It is possible to manually change the selected tool by calling the following:
```java
structureToolPicker.setSelectedTool(tool);
```
This is not necessary, however, since the buttons within the UI will call this when invoked.

You may get the currently selected tool via `structureToolPicker.getSelectedTool()`.

You may change the level of the `StructureToolPicker` via `setLevel(int level)`, and you may get the current level by calling `getLevel()`.

Finally, you may interact with the selected tool as follows:
```java
// getClickGridPosition is an example function. It is not implemented within the game.
var gridPosition = getClickGridPosition();

structureToolPicker.interact(gridPosition);
```
This will call the interact method on the selected `Tool`.

# Config
In order for this component to work, you must have created a config file names `structure_tools.json` within the `assets/configs` directory.

## Example
Here is an example config file.
```json
{
  "toolConfigs": {
    "com.csse3200.game.components.structures.tools.BasicWallTool": {
      "level": 0,
      "name": "Dirt Wall",
      "cost": {
        "Durasteel": 25
      },
      "texture": "images/structure-icons/wall.png"
    },
    "com.csse3200.game.components.structures.tools.IntermediateWallTool": {
      "level": 0,
      "name": "Stone Wall",
      "cost": {
        "Durasteel": 50
      },
      "texture": "images/structure-icons/stone_wall.png"
    }
  }
}
```
## Properties
The key for each entry (e.g. `com.csse3200.game.components.structures.tools.BasicWallTool`) must point to a class inheriting from `Tool`. The values following the class name contain the properties for that particular tool. You must define:
- level - this specifies what level the StructureToolPicker must be in order to show the tool as an option.
- name - this specified the display name to use for the tool.
- cost - this specifies the cost associated with the tool. This may be per use, per structure placed, or used another way as defined in the specified `Tool` class.
- texture - this points to a png file containing the icon to use for this tool.

## Adding your own
To add your own tool to the StructureToolPicker, you must first create a `Tool` ([see here](./Tool)). Once a `Tool` is created, you can then add a new entry to the config by creating a new key value entry within `toolConfigs`, where the key is the long name of your new `Tool` class, and the value is an object containing the properties [here](#properties).