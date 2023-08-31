# Overview

The StoryScreen class is a critical component of the GdxGame application. This class represents the game screen responsible for displaying the game's storyline and managing the main game loop. It utilizes several services and components to ensure smooth gameplay and UI interaction. The story outline as decided with the inclusion of the companion Emily Carter is designed and added .


## Table of Contents

[Story Scene ](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#story-scene)

[Usage](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#usage)

[Constructor](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#constructor)

[Methods](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#methods)

[Dependencies](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#dependencies)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/STORY-SCREEN-DOCUMENTATION#contributors)


# Story Scene

Scene 1
![Screenshot 2023-08-31 at 1 26 29 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/ac2aeb0a-b824-4f4f-9929-57bcb2007f89)

Scene 2
![Screenshot 2023-08-31 at 1 26 34 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/c33731e4-e32e-4adf-acac-0dc1c022de75)

Scene 3
![Screenshot 2023-08-31 at 1 26 36 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/2f169e7b-ad5b-45f6-bfc9-c7b4071a5067)

Scene 4
![Screenshot 2023-08-31 at 1 26 39 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/71d7d852-2ef0-4881-99ea-19babd6d531e)

Scene 5
![Screenshot 2023-08-31 at 1 26 42 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/d2daad1f-1623-44ce-b44d-353cd787e6e6)

Scene 6
![Screenshot 2023-08-31 at 1 26 45 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/ff1b79a7-2996-44ce-8927-854aa9f973ed)



## Usage

The StoryScreen class serves as the primary game screen responsible for displaying the game's storyline and managing game-related services, including rendering, input handling, and asset management.

<img width="710" alt="Screenshot 2023-08-31 at 2 26 26 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/43418125-a8b2-42d8-8703-205a72732ae4">

<img width="710" alt="Screenshot 2023-08-31 at 2 27 22 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/dd2fe8a7-544e-4a20-b664-18539ae7eafe">

<img width="721" alt="Screenshot 2023-08-31 at 2 27 57 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/9da5f989-2165-4e62-ad9d-d552b6b57b25">



## Constructor

<img width="354" alt="Screenshot 2023-08-31 at 1 12 54 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/a9987c62-3dc9-43d9-8540-5b552346f01a">

game: An instance of the GdxGame class.
The constructor initializes various game services, including input, rendering, and resources. Additionally, it loads necessary assets and sets up the game's UI.

## Methods

### render(float delta)
This method is responsible for updating and rendering the game screen. It is called continuously during the game loop and is essential for animating and updating game elements.

### resize(int width, int height)
This method is called when the screen's dimensions are resized. It ensures that the renderer adapts to the new screen size.

### dispose()
This method is called when the screen is no longer needed. It releases and disposes of resources and services, ensuring proper cleanup.

### loadAssets()
This method is responsible for loading game assets, such as textures. It is called during screen initialization to ensure that all required assets are available for rendering.

### unloadAssets()
This method unloads assets that are no longer needed, freeing up memory. It is called during screen disposal to release resources.

### createUI()
This method sets up the game's user interface, including components for rendering UI elements and capturing and handling user input. It creates an entity that manages UI-related actions and interactions.

Inside this method, the StoryActions and StoryDisplay component is added to an entity, which manages UI-related actions and interactions. Here's how it works:

<img width="693" alt="Screenshot 2023-08-31 at 1 22 58 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/d96ebf09-aab7-47c3-a96f-4f562b2d1d34">

## UML Use Case Diagram

<img width="508" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/2db61cf7-949b-4ea3-b3c9-7bc18dcecda8">



## Dependencies

LibGDX: The core framework for developing cross-platform games.

SLF4J: A simple logging facade for Java, used for logging within the class.

## Contributors

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Jival Kapoor [@jivalx](https://github.com/jivalx)

- Rachit Chaurasia [@rachitchaurasia](https://github.com/rachitchaurasia)

- Yash Mittal [@YashMitttal](https://github.com/YashMitttal)

