# Introduction
The Navigation component in our game is responsible for managing navigation between different areas or planets. It allows players to explore the game world by interacting with various planets or locations. This wiki page provides an overview of the Navigation component and its associated classes.

# Overview
The Navigation component utilizes LibGDX's scene2d.ui framework to create interactive UI elements representing planets or locations.

# Navigation Class
## Class Definition
```
package com.csse3200.game.areas;

// ... (import statements)

public class Navigation extends GameArea {
    private final TerrainFactory terrainFactory;
    private static final Logger logger = LoggerFactory.getLogger(Navigation.class);
    private static final String[] NavigationTextures = {"images/box_boy_title.png"};
    private final String image;
    
    // Constructor
    public Navigation(TerrainFactory terrainFactory, String image) {
        this.terrainFactory = terrainFactory;
        this.image = image;
    }

    // ... (other methods)
}
```

The Navigation class is the main component responsible for managing the navigation between game areas. It extends the GameArea class and includes the necessary instance variables, constructor, and methods for setting up navigation and disposing of resources.



