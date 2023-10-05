# Overview 

The Astronaut,Astro and Jail NPC and NPC Entities are  non-playable character in the game developed by Story Team. It plays a role in the game's narrative and interactions, adding depth and engagement to the player's experience. These characters are created using the provided code from the AnimationController and NPC Factory classes for the respective NPC's. The Dialogues were written by the Story Team for integrating the Story Line with the Game .

![Screenshot 2023-10-05 at 12 25 03 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/767daede-9c43-4d96-88ed-9b62c565e3f9)



## Table of Contents

[Description](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#description)

[Characteristics](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#characteristics)

[Code Implementation](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#code-implementation)

[In Game Role](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#in-game-role)

[UML Diagrams](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#uml-diagrams)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/_new#contributors)



## Description

The Astro NPC is a non-playable character in the game developed by Story Team. This character represents an astronaut and plays a crucial role in guiding the player through the game world. The Astro NPC is characterized by its animations and dialogues, providing essential information to the player in the EARTH GAME AREA.

The Astronaut NPC is another non-playable character in the game. This NPC is designed to resemble an astronaut and adds depth to the game world. The Astronaut NPC has animations and dialogues that contribute to the player's immersion in the LUSH GAME AREA .

The Jail NPC entity represents the npc Astro within the game who is encountered in a jail setting. This character plays a significant role in the game's narrative, offering quests and interactions that impact the player's journey in the EARTH GAME AREA.

## Characteristics

### Astro NPC
Appearance: The Astro NPC is visually represented with sprite animations provided by Neil . These animations include movements in different directions, managed by the AstroAnimationController component.

![Astro_NPC](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/702a6456-2372-48f9-87e6-9c71e55e805f)

Behaviour: The Astro NPC exhibits basic AI behaviour, such as  following the player character using Follow Component through Intractable Component , and initiating dialogues when interacted with.

### UML Diagram
<img width="593" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/1a5bf9cc-8988-48da-8efb-03b8c8819760">


### Astronaut NPC
Appearance: The Astronaut NPC's appearance is represented by sprite animations made by the Story Team , and these animations are managed by the AstronautAnimationController component.

![astronaut_npc](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/d164f379-1092-4eac-b4d5-3cd774f288c0)

Behavior: Similar to the Astro NPC, the Astronaut NPC also exhibits AI behavior. It can wander, interact with the player, and trigger dialogues.

### UML Diagram

<img width="721" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/19f84e7a-ef00-4eb3-af55-d1c6580a0f4d">



### Jail NPC Entity

Appearance: The Jail NPC is visually represented with animations, particularly the "jail_close" animation, which is looped. The animations are controlled by the JailAnimationController component.

![jail](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/36a58246-9188-4f61-bbb0-7fce4ccfecf8)


Behavior: The Jail NPC can be interacted with by the player. When approached and interacted with, it initiates dialogues that reveal aspects of the storyline and potential quests.

### UML Diagram

<img width="643" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/43266bca-e65b-47f4-ae31-434052f059cd">


## Code Implementation
The NPC's are  created using the provided code in the create method for all the NPC. The code initializes the NPC's components, animations, physics, and interactions.

<img width="1005" alt="Screenshot 2023-10-05 at 12 05 49 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/4ca07abf-2988-46af-8d3d-a6bb8da75594">


All the NPC are initiated in the similar way for the code provided above

The AnimationController classes for all the NPC's are  implemented with the following methods:

create(): Initializes the animator, loads the required assets, and starts the default animation.

update(): Updates the animation based on a timer. It switches between animations for different directions, creating a dynamic walking animation in case of required characteristics for The NPC.

<img width="857" alt="Screenshot 2023-10-05 at 12 07 53 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/140606994/a2dd3a24-eaf9-49b2-8494-488dd58e31c5">

All the Other Roles and Animations for Different NPC were Implemented by their own Specific Animation  Characteristics.


## In-Game Role

In the game, the Astro NPC serves as a guide and source of information for the player. When interacted with, it provides essential information about the game's objectives or storyline like Guiding towards the Spacecraft.

The Jail NPC entity role is crucial to the game's storyline. It interacts with the player to advance the narrative, provide quests, and offer information about the game world.


## UML Diagrams




## Contributors

- Rachit Chaurasia [@rachitchaurasia](https://github.com/rachitchaurasia)

- Dev Gupta [@DRG31](https://github.com/DRG31)

- Yash Mittal [@yashmitttal](https://github.com/yashmitttal)

- Aniket Gupta [@aniketgupta17](https://github.com/aniketgupta17)