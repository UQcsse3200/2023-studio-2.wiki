# Overview

Player Weapons allow the player to deal damage at a range (Both ranged and melee weapons are implemented as projectiles). This is a small range for melee weapons or a longer range for ranged weapons. Currently a melee weapon is bound to: mouse 3 (Middle Click), and a range weapon is bound to mouse 3 + d.

# Implementation
Player weapons are made possible through the Player weapon component (`Player.WeaponComponent`) which is added to the player and responds to weapon attacks triggered by the player with intern creates a weapon attack. Weapons are implemented as entities produced by the `AttackFactory` which are then spawned using the entity placement service.


The weapon entity is controlled by a `WeaponControllerComponent` this contains the logic for how each type of weapons moves. Weapons are initially spawned at the origin of the players location, additionally weapons have a direction component which is the relative mouse direction to the player at the time of attack, this direction is used for weapon movement. Ranged weapons travel directly in this direction:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/133844906/c7848188-bc0e-4721-b05f-983670c35b68)

Melee weapons initially travel 90degrees offset to this direction but rotate back around in the direction of the player to produce a circular arc to mimic a swing attack.

![image](https://github.com/UQcsse3200/2023-studio-2/assets/133844906/8f4aad5d-c119-40af-9b83-9737793705f3)

Weapon entities also make use a `HitboxComponent`, `TouchAttackComponent` and `CombatStatsComponent` to make use of the games inbuilt collision detection to deal damage.

# Future Direction
1. Currently the hitbox component is implemented to be on the player layer however this is to be put on to a new weapon layer to prevent it colliding with player only entities. 
2. The weapon was implemented using a modified version of animation render component that allowed for the rotation of image sprites however this was found to be incompatible with the game requirements and therefore images are set in a fixed direction, this is to be fixed in later updates.
3. Currently there are only two weapons that both make use of the same sprite and are both somewhat hard coded into the game, this is to be changed to make use of the weapon type class and config files to have more modular design allowing for easy implementation of new weapons.

