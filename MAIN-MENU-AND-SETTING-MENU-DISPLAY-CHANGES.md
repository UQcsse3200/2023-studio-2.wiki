# Overview

The MainMenuDisplay and  class is a UI component responsible for displaying the main menu of the game. It allows users to navigate and interact with various menu options. This documentation focuses on adding static  images to run an animation the main menu.

## Table of Contents

[Added Visual effects](https://github.com/UQcsse3200/2023-studio-2/wiki/MAIN-MENU-AND-SETTING-MENU-DISPLAY-CHANGES/_edit#added-visual-effects)

[Methods](https://github.com/UQcsse3200/2023-studio-2/wiki/MAIN-MENU-AND-SETTING-MENU-DISPLAY-CHANGES#methods)

[Animation](https://github.com/UQcsse3200/2023-studio-2/wiki/MAIN-MENU-AND-SETTING-MENU-DISPLAY-CHANGES/_edit#animation-code-explanation)

[Dependencies](https://github.com/UQcsse3200/2023-studio-2/wiki/MAIN-MENU-AND-SETTING-MENU-DISPLAY-CHANGES#dependencies)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/MAIN-MENU-AND-SETTING-MENU-DISPLAY-CHANGES#contributors)

## The base of the main menu screen's background:
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/d0701b4e-0847-46b5-a563-e7fa8f3e968d)

## Added visual effects

In the MainMenuDisplay class, the background is initialized with the following code:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/dd6b3f96-dc72-414d-b960-0025ea3eeeeb)


The buttons that are necessary for the main menu are initialized with the following code:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/b26999c1-95ea-4c53-a6bf-aaba37bcf689)

The buttons are given listeners to ensure that they work when pressed, and do not do anything when unpressed.


### Settings Display
In the SettingsMenuDisplay class, images are added to enhance the visual appeal of the main menu as shown below:

<img width="759" alt="Screenshot 2023-08-31 at 1 42 40 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/501fb01b-bcae-4e8d-8425-552b93380924">

## Main Menu

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/0a81ab15-4144-41b3-94ab-6b2e2e0abc20)



## Settings Menu

![Screenshot 2023-09-14 at 12 45 41 PM](https://github.com/UQcsse3200/2023-studio-2/assets/140570495/b9b7d07e-2310-45cd-abe9-a4f039b7e2e5)


## Methods

create()
The create method is called during component creation and is responsible for setting up the main menu's UI elements, including the title image and menu buttons

## Starry Background Explanation

The `MainMenuDisplay` class, imports a class called `MainMenuStarBackground`. This class is responsible for animating the main menu screen. It works via:

The creation of stars via the `MainMenuStarBackground` constructor, which involves:

Iterating through each of the star animation sprites via a for loop.

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/8748ac76-9dbf-477e-9695-7ba6779de72d)

Setting the animation style of the stars, and the area of the screen they can take up.

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/4b0b76bf-2ae0-4ecf-92c9-ecf7832cede1)


## Dependencies

- LibGDX: The core framework for developing cross-platform games.

## Contributors

- Yash Mittal [@YashMitttal](https://github.com/YashMitttal)

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)

- Neil Barigye [@neil-nb](https://github.com/neil-nb)
