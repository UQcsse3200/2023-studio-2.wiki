# Overview
Player Weapons allow the player to deal damage at a range (Both ranged and melee weapons are implemented as projectiles). This is a small range for melee weapons or a longer range for ranged weapons. 
There are currently 6 weapons implemented in the game, 3 melee and 3 ranged. The player starts with 1 of each type. Weapons can be swapped between using tab and used with mouse 1 (left click).
Additionally the currently equipped weapon can be visually seen next to the player.

# Implementation
Player weapons are made possible through the Player weapon component (`Player.WeaponComponent`) which is added to the player and responds to weapon attacks triggered by the player with intern creates a weapon attack. Weapons are implemented as entities produced by the `AttackFactory` which are then spawned using the entity placement service.

The weapon entity is controlled by a `WeaponControllerComponent` this contains the logic for how each type of weapons moves. Weapons are initially spawned at the origin of the players location, additionally weapons have a direction component which is the relative mouse direction to the player at the time of attack, this direction is used for weapon movement.
![image](https://github.com/UQcsse3200/2023-studio-2/assets/133844906/35b33bc1-b032-49e9-b6b8-97a4f2036cb7)

Some weapons also make use of weapon target component allowing for targeting capabilities, this allows for melee weapons to track the player, meaning if the user swings a sword the sword with move with the player. This also allows for homing with the missile launch that tracks the players mouse.

![image](https://github.com/UQcsse3200/2023-studio-2/assets/133844906/8f4aad5d-c119-40af-9b83-9737793705f3)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/133844906/e187dd41-c6c4-4a77-83fe-df2adc725136)

Weapon entities also make use a `HitboxComponent`, `TouchAttackComponent` and `CombatStatsComponent` to make use of the games inbuilt collision detection to deal damage.

# Future Direction
- There are still minior issues with weapons interaction with enemies that need to be addressed
- Some weapon animations are not the cleanest and could be improved through making more sprite sheets
- There are still only a limited number of weapons in the game and this could be increased


