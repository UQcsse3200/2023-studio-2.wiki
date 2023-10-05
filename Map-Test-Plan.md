# Spawning Custom Map Environment

The testing done to make sure that the custom tiled map appears on the screen was fairly simple as it was done by making sure that in the EarthGameArea, the spawnEnvironment() method made the map appear on the screen. We needed to test this as it was crucial in making sure that the custom map did indeed appear on the screen for the player, otherwise the entire experience could be ruined.

```java

void spawnEnvironmentTest() throws NoSuchMethodException, InvocationTargetException, IllegalAccessException {

    TerrainFactory terrainFactory = mock(TerrainFactory.class);
    TiledMapTileLayer tileLayer = mock(TiledMapTileLayer.class);
    TiledMap tiledMap = mock(TiledMap.class);
    GdxGame gdxGame = mock(GdxGame.class);
    MapLayers mapLayers = mock(MapLayers.class); // Mock MapLayers

    EarthGameArea earthGameArea = new EarthGameArea(terrainFactory, gdxGame);
    earthGameArea.terrain = mock(TerrainComponent.class);
    when(earthGameArea.terrain.getMap()).thenReturn(tiledMap);
    when(tiledMap.getLayers()).thenReturn(mapLayers); // Return the mock MapLayers
    when(mapLayers.get("Tree Base")).thenReturn(tileLayer); // Return the mock TileLayer

    EarthGameArea spyEarthGameArea = spy(earthGameArea);
    Method spawnEnvironmentMethod = EarthGameArea.class.getDeclaredMethod("spawnEnvironment");
    spawnEnvironmentMethod.setAccessible(true);
    spawnEnvironmentMethod.invoke(spyEarthGameArea);
}
```
# Creating Custom Collisions

Testing the custom collision boxes was done by creating a custom collider and then verifying it was the same as a box of the same size. This ensures that the custom collision boxes are actually being created at the correct size and location, and if there is an error in this function, it would mean the player would have their movement hindered by a seemingly invisible wall.

```java
void testSetCustomCollider(){

  ColliderComponent colliderComponentMock = mock(ColliderComponent.class);
  Entity entity = new Entity().addComponent(colliderComponentMock);

  PhysicsUtils.setCustomCollider(entity, 2.0f, 3.0f, 0.5f, 0.5f);
  verify(entity.getComponent(ColliderComponent.class)).setAsBox(
          new Vector2(2.0f, 3.0f), new Vector2(0.5f, 0.5f));

}
```

# Testing Custom Collision Box Location

The exact position of a collision box relative to the sprite location was tested manually. By enabling the debug mode in game, the outlines of all collision boxes are displayed on the screen. This was used to alter the locations of the collision boxes so they are properly centered around the sprite.