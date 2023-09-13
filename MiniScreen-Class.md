# **Description**
The MiniScreen class is a fundamental component of the game's user interface, responsible for displaying an initial mini-screen. It initializes various game services, loads essential game assets, and creates the user interface elements for the mini-screen. This class is vital for the introductory sequence of your game.

### Constructors
```/**
 * Constructs a MiniScreen instance.
 *
 * @param game The GdxGame instance that manages the game.
 */
public MiniScreen(GdxGame game) {
    // Constructor implementation
}
```
### Methods
**render(float delta)**

* Description: Renders the mini-screen.
* Parameters:
* delta: The time elapsed since the last render frame.

Usage: Call this method to render the content of the mini-screen.
```@Override
public void render(float delta) {
    // Render implementation
}
```

**resize(int width, int height)**

* Description: Resizes the mini-screen when the game window size changes.
* Parameters:
width: The new width of the game window.
height: The new height of the game window.
* Usage: Call this method to adjust the mini-screen's size when the game window is resized.

```
@Override
public void resize(int width, int height) {
    // Resize implementation
}
```
**resize(int width, int height)**
* Description: Resizes the mini-screen when the game window size changes.
* Parameters:
width: The new width of the game window.
height: The new height of the game window.
* Usage: Call this method to adjust the mini-screen's size when the game window is resized.
```@Override
public void resize(int width, int height) {
    // Resize implementation
}
```

**dispose()**
* Description: Disposes of resources and clears services when the mini-screen is no longer needed.
* Usage: Call this method when the mini-screen is no longer in use to release resources and services.
```
@Override
public void dispose() {
    // Dispose implementation
}
```
### Private Methods
**loadAssets()**
* Description: Loads required game assets, such as image textures.
* Usage: Called during initialization to load necessary assets.
```
private void loadAssets() {
    // Asset loading implementation
}
```

**private void loadAssets() {
    // Asset loading implementation
}

**private void loadAssets() {
    // Asset loading implementation
}

**unloadAssets()**
* Description: Unloads game assets that are no longer needed.
* Usage: Called when the mini-screen is disposed to free up memory.
```private void unloadAssets() {
    // Asset unloading implementation
}
```

**createUI()**
* Description: Creates the user interface elements for the mini-screen, including a background image and a button to launch the game mission.
* Usage: Called during initialization to set up the mini-screen's UI.
```
private void createUI() {
    // UI creation implementation
}
```

+-----------------------------------+
|             GdxGame              |
+-----------------------------------+
| - screen: ScreenType             |
+-----------------------------------+
| + setScreen(ScreenType): void    |
+-----------------------------------+
            |
            |
            v
+-----------------------------------+
|           MiniScreen             |
+-----------------------------------+
| - game: GdxGame                  |
| - renderer: Renderer             |
| - introScreenAssets: String[]    |
+-----------------------------------+
| + MiniScreen(GdxGame)            |
| + render(float): void            |
| + resize(int, int): void         |
| + dispose(): void                |
| - loadAssets(): void             |
| - unloadAssets(): void           |
| - createUI(): void               |
+-----------------------------------+
            |
            |
            v
+-----------------------------------+
|       MiniScreenDisplay          |
+-----------------------------------+
| - game: GdxGame                  |
| - background: Image              |
| - rootTable: Table               |
+-----------------------------------+
| + MiniScreenDisplay(GdxGame)     |
| + create(): void                 |
| - addUIElements(): void          |
| - startGame(): void              |
| + draw(SpriteBatch): void        |
| + update(): void                 |
| + dispose(): void                |
| + setSkin(Skin): void            |
+-----------------------------------+