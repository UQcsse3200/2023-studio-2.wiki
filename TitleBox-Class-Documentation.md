# Overview

The TitleBox class is a custom dialog box designed for use in the [GdxGame] application. It serves as an introductory dialog box that presents a game's story and allows the user to start the game. This class extends the LibGDX Dialog class and provides a structured and visually appealing way to present game-related information.

<img width="1212" alt="Screenshot 2023-08-31 at 1 01 22 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/de747785-83a7-4177-a628-142a0fac5bee">



## Table of Contents

[Usage](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#usage)

[Constructor](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#usage)

[Methods](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#methods)

[Event Handling](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#event-handling)

[Example Usage](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#example-usage)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/TitleBox-Class-Documentation#contributors)

## Usage
The TitleBox class can be used to display a dialog box with a title, a story description, and a start button. It's typically used to introduce the game's storyline to the player and allows them to begin the game when ready.

The Title Box has been used in the following Classes :-

<img width="674" alt="Screenshot 2023-08-31 at 12 45 19 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/8edb937a-21ec-4532-ac67-b250b18edf83">

## Constructor

<img width="527" alt="Screenshot 2023-08-31 at 12 34 53 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/6ebea8f6-3845-44d1-9c41-2cf87082f96e">


game: An instance of the GdxGame class.
title: The title to display in the dialog box.
skin: The skin to use for styling the dialog box components.

## Methods

showDialog(Stage stage)
This method adds the TitleBox instance to the specified stage, making it visible to the user.

<img width="437" alt="Screenshot 2023-08-31 at 12 38 09 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/8aede8ec-bdf0-40e0-a195-d20da8bf4907">

stage: The Stage where the dialog should be displayed.

## Event Handling

The TitleBox class uses event handling to respond to button clicks. When the "OK" button is clicked, it triggers the "ok" event, which can be handled externally.

To handle the "ok" event, you can add a listener to an instance of the Entity class. In the provided example, the onOK() method is called when the "OK" button is clicked, and it changes the game's screen to GAME_STORY.

## UML Use Case Diagram

<img width="402" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/fc32e71e-f94c-4124-862f-6cc32f478c8d">



## Example Usage

<img width="551" alt="Screenshot 2023-08-31 at 12 39 59 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/450184ed-571f-45a9-9c9d-1a7ef07a4377">

## Contributors

- Dev Gupta [@DRG31](https://github.com/drg31) 

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Yash Mittal [@YashMitttal](https://github.com/yashmitttal)

