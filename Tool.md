See also [StructureToolPicker](https://github.com/UQcsse3200/2023-studio-2/wiki/StructureToolPicker).

`Tool` is an abstract class which can be inherited to create a new tool for the `StructureToolPicker`. `Tool` stores the cost associated with the tool. This could be a charge per use, a charge per structure placed, or any other charge in line with the requirements of the tool. It also defined an abstract function `interact(Entity player, GridPoint2 position)` which is called by `StructureToolPicker` when the tool is selected and interacted with. `Tool` also stores a range, which limits the range from the player entity in which interact may be called and succeed.

# Usage
To create a new tool, you should first include and inherit from `Tool`. You must implement the abstract interact function in this subclass. You must also implement a public constructor, although this can just call the parents constructor.

```java
include com.csse3200.game.components.structures.tools.Tool;

public class ExampleTool extends Tool {
    public Tool(ObjectMap<String, Integer> cost) {
        super(cost);
    }

    @Override
    public boolean interact(Entity player, GridPoint2 position) {
        // implement interact logic here
        return true;
    }
}
```

Once a new tool has been implemented, you must add it to the `structure_tools.json` config file in order to access it via the `StructureToolPicker`. Instructions on how to do this can be found [here](https://github.com/UQcsse3200/2023-studio-2/wiki/StructureToolPicker#adding-your-own).
# Example
Here is an example of a tool within the game. The HealTool is used to heal entities.
```java
public class HealTool extends Tool {
    public HealTool(ObjectMap<String, Integer> cost) {
        super(cost);
    }

    @Override
    public boolean interact(Entity player, GridPoint2 position) {
        // For checking whether the player has clicked on an entity
        Entity clickedEntity = determineSelectedEntity(position);

        if (clickedEntity == null) {
            return false;
        }

        // For checking whether the clicked entity has a CombatStatsComponent
        CombatStatsComponent combatStats = clickedEntity.getComponent(CombatStatsComponent.class);

        if (combatStats == null) {
            return false;
        }

        // For setting the health of the clicked entity to 100
        combatStats.setHealth(combatStats.getMaxHealth());
        return true;
    }

    private Entity determineSelectedEntity(GridPoint2 position) {
        return ServiceLocator.getStructurePlacementService().getStructureAt(position);
    }
}
```
# Specialised Abstract Classes
Currently there exists one specialised abstract class which you can implement instead to provide some additional base functionality. This is the `PlacementTool`.
## PlacementTool
`PlacementTool` is an abstract `Tool` class which implements the interact method to place a structure at the interacted position.
```java
    @Override
    public boolean interact(Entity player, GridPoint2 position) {
        if (!isPositionValid(position)) {
            return false;
        }

        if (!hasEnoughResources()) {
            return false;
        }

        PlaceableEntity newStructure = createStructure(player);
        newStructure.addComponent(new CostComponent(cost));

        ServiceLocator.getStructurePlacementService().placeStructureAt(newStructure, position, false, false);

        return true;
    }
```

In turn, it instead requires you to implement the abstract method `createEntity(Entity player)` in a base class. This method should return a new instance of the structure to place. See this implementation in the BasicWallTool as an example.
```java
    @Override
    public PlaceableEntity createStructure(Entity player) {
        return BuildablesFactory.createWall(WallType.basic, player);
    }
```
