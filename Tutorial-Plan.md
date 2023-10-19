# Overview
The `tutorial` was going to be responsible for providing the player with the required information about the game controls and making the player go through the entire game controls/ features one at a time. Unfortunately, it was deemed that it would be too time consuming to implement in time for the final sprint. You can find the original plan for the tutorial below.

## Usage

Players can call the tutorial from the main menu screen by clicking the **tutorial** button, which calls the new Tutorial Screen, which extends the ScreenAdapter.

# Sections
## Movement
This section will introduce movement to the player. The plan for this section can be seen below.
```mermaid
flowchart TD
    A[Movement Section] --> walk(Walk with WASD)
    walk -->|W, A, S, and D pressed| dash(To dash, press space)
    dash -->|space pressed| end_movement[End Movement Section]
```

## Attack Section
This section will introduce enemies and how to attack them to the player. Here is a flow diagram for the section.
```mermaid
flowchart TD
    B[Attack Section] --> melee(Select your melee weapon with 1)
    melee -->|1 pressed| spawn_enemy[spawn 1 enemy]
    spawn_enemy --> attack(attack by pressing left click)
    attack -->|enemy killed| ranged(Select your ranged weapon with 2)
    ranged -->|2 pressed| spawn_enemy_2[spawn 1 enemy]
    spawn_enemy_2 --> attack_range(attack by pressing left click)
    attack_range -->|enemy killed| end_attack[End Attack Section]
```

## Structure Section
This section will introduce how to place, pickup, and heal structures to the player. The plan for the section is as follows.
```mermaid
flowchart TD
    structure_section[Structure Section] --> hammer(Select the hammer with 3)
    hammer -->|3 pressed| structure_menu(Bring up the structure menu with T)
    structure_menu -->|U pressed| select_dirtwall(Select the dirt wall)
    select_dirtwall -->|Dirt wall selected| place_wall(Place the dirt wall with left click)
    place_wall -->|Dirt wall placed| stone_wall(Now select the stone wall)
    stone_wall -->|Stone wall selected| upgrade_wall(Now click on the dirt wall to upgrade it)
    upgrade_wall -->|Dirt wall upgraded| pickup_wall(Pick up the stone wall with right click)
    pickup_wall -->|Stone wall picked up| heal_tool(Now select the heal tool)
    heal_tool -->|Heal tool selected| heal_wall(Heal the damaged wall)
    heal_wall -->|Wall healed| end_structure[End Section]
```

## Resource Section
This section will introduce resource management and resource uses to the player. The plan for this section is as follows.
```mermaid
flowchart TD
    resource_section[Resource Section] --> select_extractor(Select the extractor through the structure menu)
    select_extractor -->|Extractor selected| place_extractor(Place the extractor on the ore deposit)
    place_extractor -->|Extractor placed| spawn_enemy_3[Spawn 5 enemies]
    spawn_enemy_3 --> defend_extractor(Defend the extractors)
    defend_extractor -->|Enemies defeated| unlock_tree(Open the unlock tree with U)
    unlock_tree -->|U pressed| unlock_item(Unlock an item)
    unlock_item -->|Item unlocked| enter_spaceship(Interact with spaceship using F)
    enter_spaceship -->|Spaceship entered| end_resource[End Section]
```

# Examples
Sample Output with new map in the bg:

<img width="709" alt="Screenshot 2023-10-05 at 2 59 49 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/78434240/9ff71e7a-f86f-4ce4-93ed-1afb84f364be">


# UML Diagram
<img width="417" alt="Screenshot 2023-10-05 at 2 54 11 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/78434240/c80b95f0-9994-47a0-951e-4ba27413ec63">
