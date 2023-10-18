# **Overview**

The player heads up display (HUD) refers to the player information displayed in the top left of the screen during the main game (does not appear in menu screens). The elements included in the HUD are:
* Current planet display
* Player health bar
* Player dodge status
* Current player lives
* Current weapon ammunition 

![Screenshot 2023-10-04 at 10 38 55 pm](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/8d9e670f-25ee-4278-bcfa-982c6d284987)

## **HUD Assets**

Numerous assets were created (by Damian Bellew using [Piskel](https://www.piskelapp.com)) for the HUD. These include:

* HUD element frames
![planet-frame](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/b1513d98-e4db-406f-9d5a-0939c7126314)
![statbar](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/7f37f5fc-6370-48af-80cf-7446f18ea148)
![widestatbar](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/91896bd0-4ea6-4b67-936f-a06ee8c478cf)

* HUD element fills
![bar-fill](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/789eef26-b6fe-4128-8258-9f7ea2acc443)
![bar-fill4](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/3936148e-4596-43bc-a8ec-8934e7d8e5ea)
![bar-fill5](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/40a2506f-5616-422c-8a7e-bb814e1ed68c)
![bar-fill2](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/da2e3f60-2005-4d91-ab49-66ca221806ca)
![bar-fill3](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/11eb4d93-3539-4c1f-bc89-7bfbc3202462)
![hearts](https://github.com/UQcsse3200/2023-studio-2/assets/109852290/18c51d65-8542-4556-9716-941824bfb0b1)

## **HUD Actions**

**Planet Display**

The current planet is displayed in the top left of the screen. The UI includes the associated planet image used in the space-map screen. Below that in the frame, the name of the planet is displayed

**Health Bar**

The health bar is the top element of the player stats section of the HUD. It is a green bar (green is intuitively indicative of health) which resizes depending on the health of the player. To the right, the numerical value of player health is displayed.

Each time the player's health changes, the bar width and health label change accordingly.

When the player's health drops below 40%, it changes to an orange fill, to warn the player of low health. When the health drops below 20%, then the fill transitions to red.


**Dodge Bar**

The dodge bar is a blue bar which indicates the availability of the dodge move. When available, the bar is full, and a "Ready!" label is displayed. When unavailable, the bar displays a "refilling" animation, and there is not "Ready!" label.

Each time the player dodges, the bar width and dodge label change accordingly. Additionally, the bar fill temporarily becomes a dark blue, indicating that the dodge is not yet ready.


**Player Lives**

Simply, the number of player lives is displayed as the number of hearts.


**Current Weapon Ammunition**

Within the current weapon ammunition HUD element, there are 3 pieces of information displayed to the user. First, is an image of the currently equipped weapon, next is the current ammunition of the equipped weapon, and finally is the total max ammunition of the equipped weapon.

## **UML Diagram**

The UML diagram has been designed in accordance with _**[PlayerStatsDisplay](https://github.com/UQcsse3200/2023-studio-2/wiki/UML-Diagram-for-Player-Stats)**_ Class. 
