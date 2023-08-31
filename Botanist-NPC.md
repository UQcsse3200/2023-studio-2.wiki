# Overview 

The Botanist NPC is a non-playable character in the game developed by [Your Game Development Studio Name]. It plays a role in the game's narrative and interactions, adding depth and engagement to the player's experience. This character is created using the provided code from the BotanistConfig, BotanistAnimationController, and NPCFactory classes.

![Screenshot 2023-08-31 at 2 16 17 AM](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/15784985-1809-49e1-ae89-1f7d74627b5e)


## Table of Contents

[Description](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#description)

[Characteristics](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#characteristics)

[Code Implementation](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#code-implementation)

[In Game Role](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#in-game-role)

[Trivia](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#trivia)

[Contributors](https://github.com/UQcsse3200/2023-studio-2/wiki/Botanist-NPC#contributors)



## Description
The Botanist NPC is characterized as an elderly individual with a strong passion for botany and the study of plants. With a kind and knowledgeable demeanor, the Botanist offers valuable information about flora, quests related to gardening, and may play a crucial role in advancing the player's progress through quests or tasks.

## Characteristics
Appearance: The Botanist NPC is represented by a sprite with dimensions of 160x16 pixels, as defined in the botanist.atlas texture atlas.
Animations: The Botanist NPC has various animations, including idle and wandering animations in both left and right directions. These animations are managed by the BotanistAnimationController component.
Behavior: The Botanist NPC is equipped with an AI task component that allows it to perform tasks such as wandering around its designated area or interacting with the player character.
Interaction: When approached by the player character, the Botanist NPC can initiate dialogues or provide quests related to plant-related topics, resource gathering, or environmental challenges.

## Code Implementation

- BotanistConfig Class
The BotanistConfig class defines the properties of the Botanist NPC, including health and healing abilities. These properties are used during the NPC's creation.

![idea64_pBdQOlpBgt](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/f7b9cdb5-4dcc-49a8-b6a1-4c913249c885)


- BotanistAnimationController Class
The BotanistAnimationController class manages the animations of the Botanist NPC. It listens to events triggered by the NPC's state and plays corresponding animations. Animations include idle animations and animations for starting to wander.

![idea64_qkbrtSpfqO](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/e8f05c99-de77-4ee1-acdb-ec58d87cd643)

- NPCFactory Class
The NPCFactory class is responsible for creating non-playable character entities, including the Botanist NPC. The createBotanist method in this class initializes the Botanist NPC's components, such as the physics component, collider component, and animation controller. The Botanist's appearance is defined by the oldman_down_1.png image. Additionally, the NPC is equipped with an AI task component to enable wandering behaviour.

![idea64_Gz6DQVgCor](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/1a3d4143-99e9-474c-a33b-8adbce497ddd)


- EarthGameArea class
The EarthGameArea class represents the planet Earth area within the game developed by Studio-2. This class is responsible for creating and managing the gameplay environment for the Earth region, including terrain, entities, obstacles, enemies, power-ups, and more.

![idea64_ihuWJRg5Da](https://github.com/UQcsse3200/2023-studio-2/assets/140606994/0e8958cf-638f-4f66-8804-febd568e72e6)


## In-Game Role
The Botanist NPC serves as a source of valuable information, quests, and interactions for players interested in exploring the game's botanical aspects. Players can engage with the Botanist to learn about plant species, gather resources, and potentially contribute to the game's narrative progression.

## UML Use Case Diagram

<img width="529" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/3b7c8d00-3b35-4bec-ae25-7043e8c58e2e">



## Trivia
The Botanist NPC's appearance is inspired by an elderly botanist character, with attention to detail in animations and interactions.
The animations for the Botanist's idle and wandering states provide a dynamic and immersive experience for players.
As the game's development continues, the Botanist NPC has the potential to evolve with additional features, dialogues, and quests, making it an integral part of the player's journey through the game world

## Contributors

- Rachit Chaurasia [@rachitchaurasia](https://github.com/rachitchaurasia)

- Dev Gupta [@DRG31](https://github.com/DRG31)