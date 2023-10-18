# Overview
[Player Death](https://github.com/UQcsse3200/2023-studio-2/issues/151) implements both a death screen, which shows up after the player's health reaches zero, as well as a death animation of the player's character, which is shown before the death screen pops up. The player death event is integral to the game's function, as it gives meaning to the player's health and the enemies' attacks. Once the player dies, they are given the choice to respawn or exit to the main menu screen. 

Player death is closely linked to [Player Lives](https://github.com/UQcsse3200/2023-studio-2/wiki/Player-Lives) since four death screen images must be created to accommodate for the player having either 3, 2, 1, or 0 lives remaining. Furthermore, after the player dies with zero lives remaining, they will no longer be given the option to respawn into the current game, and instead must exit to the main menu and restart. 

# Design
Death animation assets were sourced from a [free skeleton asset pack](https://snoblin.itch.io/pixel-rpg-skeleton-free/download/eyJleHBpcmVzIjoxNjk0NDg0ODI5LCJpZCI6MTg1NDg1M30%3d.xlkBF5oDsyuThmy836IvOWuV08E%3d) and were selected to show the player dying by becoming a skeleton and crumbling. Since the pixel layout matches that of the player assets (16x16 pixels), it aligns with the [Game Design](https://github.com/UQcsse3200/2023-studio-2/wiki/Game-Design-Document-%E2%80%90-Studio-2-Escaping-Earth) objective.

The death screen was designed using the chosen font of [Kenvector Future Thin](https://eng.m.fontke.com/font/221147122/download/) and hearts closely resembling that of Minecraft. The two options given to the player are to either respawn in the current level or exit to the main menu (and thus restart the game).

The skeleton asset pack is seen below:

![Skeleton Asset Pack](https://github.com/UQcsse3200/2023-studio-2/assets/140563158/4b6ddea6-8c87-453b-b030-08baf80c0b53)

The death screen image is seen below:
![deathscreen_3](https://github.com/UQcsse3200/2023-studio-2/assets/140563158/73e0f8c1-159e-40a1-871e-1b1f26b37852)

## Key Components for Death Screen
* `DeathScreenActions` class was created to implement the events of respawning the player in the `MainGameScreen` or exiting to the `MainMenuScreen`.
* `DeathScreenDisplay` class was created to implement the UI of the two buttons (Respawn and Exit to Main Menu).
* `PlayerDeathScreen` class was created to implement both the `DeathScreenActions` and the `DeathScreenDisplay`.
* `CombatStatsComponent` was modified to trigger the change of screen display to the `PlayerDeathScreen` when the player's health reaches zero (in the `setHealth` function). This is triggered 750ms after the player's 'death', to allow time for the death animation to play.

## Key Components for Death Animation 
* `player.png` and `player.atlas` image/file were modified to include the skeleton death animation ("Character_Death") and the reference to it.
* `PlayerFactory` class was modified to add the animation of the "Character_Death".
* `CombatStatsComponent` was modified to trigger the player's death animation when the player's health reaches zero.
* `PlayerAnimationController` was modified to include an `animateDeath` function, which starts the "Character_Death" animation. 
* `MainGameScreen` was modified to include an `initiateDeathScreen` function, which renders the `PlayerDeathScreen`.

# Testing plan
The death screen has been tested according to the [Player Death Testing Plan](https://github.com/UQcsse3200/2023-studio-2/wiki/Player-Death-Testing-Plan).

# Class interaction / UML Diagrams
![uml_diagram](https://github.com/UQcsse3200/2023-studio-2/assets/140563158/0097f512-5cb8-4855-a19f-b3cd982a47ae)
_To enlarge: Right click -> Open image in new tab_

