# Spawning Custom Map Environment

The testing done to make sure that the custom tiled map appears on the screen was fairly simple as it was done by making sure that in the EarthGameArea, the spawnEnvironment() method made the map appear on the screen. We needed to test this as it was crucial in making sure that the custom map did indeed appear on the screen for the player, otherwise the entire experience could be ruined.

`    @Test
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
    }`

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140146232/932ab638-8b03-4403-ac4b-77ec5a31deb9)

# Creating Custom Collisions