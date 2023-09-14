# InitialScreen and InitialScreenDisplay Classes

This Wiki page provides an overview of the `InitialScreen` and `InitialScreenDisplay` classes in the game project. These classes are responsible for managing the initial screen, loading assets, and creating the user interface for the game's introduction sequence.

## Table of Contents

1. [InitialScreen Class](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#initialscreen-class)
2. [InitialScreenDisplay Class](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#initialscreendisplay-class)

## InitialScreen Class

The `InitialScreen` class is responsible for managing the initial screen of the game. It handles asset loading, UI creation, and rendering.

### Class Structure

- `logger`: An instance of the SLF4J Logger for logging messages.
- `introScreenAssets`: An array of file paths to image textures required for this screen.
- `game`: The main game instance.
- `renderer`: The renderer responsible for rendering the screen.


## InitialScreenDisplay Class

The `InitialScreenDisplay` class is a user interface component responsible for displaying the initial story sequence.

### Class Structure

- `game`: The main game instance.
- `font`: BitmapFont for text rendering.
- `textAnimationDuration`: Duration of the text animation.
- `spaceSpeed`: Speed of the planet's movement.
- `planetToTextPadding`: Padding between the planet and the text.
- `background`: Image for the starfield background.
- `planet`: Image for the animated planet.
- `rootTable`: Table for UI layout.
- `tweenManager`: TweenManager for animations.
- `storyLabel`: Label for displaying the story text.

### Methods
### Text Animation with TweenEngine

One of the key features of the `InitialScreenDisplay` class is the text animation that introduces the game's story. This animation is achieved using the TweenEngine library, which provides a powerful way to create smooth and controlled animations. Here's how the text animation works:

#### `private void setupTextAnimation()`

- `setupTextAnimation()`: This method configures and starts the text animation using the TweenEngine library. Here's a breakdown of how it works:

    - **Tween Registration**: The class `LabelAccessor` is registered as a TweenAccessor for the `Label` class. This allows the TweenEngine to animate properties of `Label` instances, such as alpha (transparency).

    - **Initial Alpha**: The initial alpha value of the `storyLabel` (the Label displaying the story text) is set to 0, making it fully transparent.

    - **Tween Configuration**: The `Tween.to` method is used to configure the animation. It targets the `storyLabel` to gradually change its alpha value to 1 (fully opaque) over a duration of `textAnimationDuration` seconds. The animation easing function is set to Quint.OUT for a smooth exit animation.

    - **Start Animation**: The animation is started using the `tweenManager`.

### Final Output 

![Screenshot 2023-09-14 at 12 29 43 PM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/ee49946a-b5a6-4732-a0e7-671b49c416ab)

## Dependencies

- LibGDX: The core framework for developing cross-platform games.

## Contributors

- Yash Mittal [@YashMitttal](https://github.com/YashMitttal)

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

