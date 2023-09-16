# Overview

The DialogBox class is a custom dialog box designed to be used by everyone who wants to implement a dialog pop up component for interaction alerts and more  . It serves as an introductory dialog box that presents an dialog box when the player clicks F when he encounters the Botanist cum Wizard in the game game. This class extends the LibGDX Dialog class and provides a structured and visually appealing way to present game-related information.

![Screenshot 2023-09-14 at 1 24 39 PM 1](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/9dbedd7f-ac41-42db-99ad-89794986f29a)

## UML Diagrams
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/539df7ca-9290-4d7d-90bd-e4c754e1efb2)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140365701/8de9d8a7-e874-4359-877e-1ac4314e1f97)




## Table of Contents

[Usage](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#usage)

[Methods](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#methods)

[Event Handling](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#event-handling)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#contributors)

## Usage
The DialogBox class can be used to display a dialog box with the desired text , and a  button. 


## Methods

showDialog(Stage stage)
This method adds the Dialog instance to the specified stage, making it visible to the user.

<img width="437" alt="Screenshot 2023-08-31 at 12 38 09 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/8aede8ec-bdf0-40e0-a195-d20da8bf4907">

stage: The Stage where the dialog should be displayed.

## Event Handling

The DialogueBox class uses event handling to respond to button clicks. When the "OK" button is clicked, it triggers the "ok" event, which can be handled externally and removes the stage.

To handle the "ok" event, you can add a listener to an instance of the Entity class. In the provided example, the onOK() method is called when the "OK" button is clicked.


## Contributors

- Dev Gupta [@DRG31](https://github.com/drg31) 

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Yash Mittal [@YashMitttal](https://github.com/yashmitttal)
