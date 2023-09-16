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
![Story_1](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/4a1e36e5-b8ba-43cc-8631-5333293cb964)


Scene 2
![Story_2](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/d3664f8e-71e1-49ce-bfad-66bb0cf74332)

Scene 3
![Story_3](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/086958a7-22ea-463f-a451-12cbf2d312f1)

Scene 4
![Story_4](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/48df225e-4c63-4d90-93b2-ddde5c134f00)

Scene 5
![Story_5](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/53462da7-9233-454e-9148-92ea92d648cf)

Scene 6
![Story_6](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/d7e4f278-5e33-4bd2-a14a-8c574ae5d7e2)



## Usage

The StoryScreen class serves as the primary game screen responsible for displaying the game's storyline and managing game-related services, including rendering, input handling, and asset management.In the Sprint 2 we have freshly designed the new images as discussed with the art committee and other teams. We collaborated with Neil a member of the ships and extractor team . Post Collaboration our entire team got together and discussed amongst ourselves as well as other teams and came to the conclusion the post these new images as our story screen 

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

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/a7f5b422-a3c3-4202-bfcb-1c67c02e7d5d)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/d85dec19-b390-470b-8958-4ce591656ed1)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/93e1b581-7d62-4fff-addd-605422ff7e17)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/4e94e6c1-c379-4842-8f7b-e7c47a24829c)


## Dependencies

LibGDX: The core framework for developing cross-platform games.

SLF4J: A simple logging facade for Java, used for logging within the class.

## Contributors

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Jival Kapoor [@jivalx](https://github.com/jivalx)

- Rachit Chaurasia [@rachitchaurasia](https://github.com/rachitchaurasia)

- Yash Mittal [@YashMitttal](https://github.com/YashMitttal)

