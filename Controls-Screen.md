# Controls Screen

The Controls Screen in the game provides an overview of control instructions, allowing players to familiarize themselves with the game's controls before playing. This page describes how the Controls Screen looks and lists all the game controls. Additionally, it briefly explains the relevant classes used in creating this screen.


## Table of Contents

[Controls Screen UI](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#controls-screen-ui)

[Game Controls](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#game-controls)

[Classes Used in Controls Screen](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#classes-used-in-controls-screen)

[Conclusion](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#conclusion)

[Dependencies](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#dependencies)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#contributors)


## Controls Screen UI

The Controls Screen has a clean and informative user interface:

<img width="839" alt="Controls" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/3adc284b-5607-4bee-8590-f5ac50ee5626">

## UML Diagrams
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/b1516ce3-cd0e-4eb6-a5b7-4c5602a21d83)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/7be792d2-2552-41b2-bc38-9920748d0459)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/9602e7bf-d086-4daa-a127-bb3d4f45c31c)




- **Control Instructions**: The center of the screen displays instructions for the game controls. These instructions help players understand how to navigate and interact within the game.

- **Exit Button**: Located at the bottom  of the screen, the "Exit" button allows players to return to the settings  menu when clicked.

## Game Controls

Here is a list of all the game controls:

- **Move Forward**: Press the **W** key to move your character forward.
- **Move Backward**: Press the **S** key to move your character backward.
- **Move Left**: Press the **A** key to move your character left.
- **Move Right**: Press the **D** key to move your character right.

## Classes Used in Controls Screen

### `ControlsScreen` Class

The `ControlsScreen` class is responsible for managing the Controls Screen. It handles asset loading, UI creation, and rendering. The class structure includes methods for rendering and disposing of resources.

### `ControlsScreenDisplay` Class

The `ControlsScreenDisplay` class is a UI component responsible for displaying the user interface of the Controls Screen. It uses a `Table` layout to organize and present control instructions to players.

### `ControlsScreenActions` Class

The `ControlsScreenActions` class defines actions and event listeners for the Controls Screen. It registers event listeners for key input events (W, A, S, D) and the "exit" event triggered by the exit button. These event listeners allow the game to respond to player input.

## Conclusion

The Controls Screen provides essential information about the game's controls, ensuring that players are well-prepared to dive into the gameplay. The user-friendly interface and clear instructions make it easy for players to understand and remember the controls.

## Dependencies

- LibGDX: The core framework for developing cross-platform games.

## Contributors

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Jival Kapoor [@JivalX](https://github.com/JivalX)

- Yash Mittal [@YashMitttal](https://github.com/YashMitttal)