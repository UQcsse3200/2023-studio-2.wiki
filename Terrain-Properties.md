There are many different textures for the ground the player moves over, and these textures may have special properties to them that affect gameplay.
# Speed Modification
In the Tiled map editor, there is a section for defining custom properties for each tile in the tileset. The basic ground tiles (grass and path) have a property called `speedMult`. This property will affect the player's movement speed as they pass over it. The grass tiles will multiply the speed by 0.85x, slightly slowing the player down from their maximum speed, while path tiles have a value of 1.0, meaning the player will move at regular speed.

These properties are retrieved using a function `getSpeedMult()` in `GameArea.java`.

```java
public static float getSpeedMult() {
    TiledMapTileLayer collisionLayer = (TiledMapTileLayer) terrain.getMap().getLayers().get("Base");
    Vector2 playerPos = getPlayer().getPosition();
    TiledMapTileLayer.Cell cell = collisionLayer.getCell((int) (playerPos.x * 2), (int) (playerPos.y * 2));
    Object speedMult = cell.getTile().getProperties().get("speedMult");

    return speedMult != null ? (float)speedMult : 1f;
}
```

The function finds the tile the player is currently standing on, and if it has a `speedMult` property in the .tsx file, will return the floating point number listed. If not, the multiplication factor will be assumed to be 1.0.

The `speedMult` value is then retrieved by `updateSpeed()` in `PlayerActions.java`, where the player's `walkDirection` vector is scaled in the x and y direction using the `speedMult` value before it is applied as a linear impulse.