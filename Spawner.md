## Overview

The Spawner is used to allow the game dev to place an enemy spawners anywhere on the map. The spawner gives the game dev the options to choose the type of enemy to spawn and the difficulty of the game by adjusting the amount of enemies to spawn on each wave.

The spawner can be further configured to adjust the wave delay and the spawn rate for further freedom in adjustments.

## Implementation

The spawner entity is created like any other structural entity in the `StructureFactory`. The entity is created with a component called `SpawnerComponent`, which allows the component to access the game time and update the spawner by placing the enemy onto the gameArea via the `ServiceLocator`.

To adjust the amount of enemies to spawn, it is required to change the quantities in the `spawner.json` file on each level config, where each wave has three spawning types. The spawner will spawn these enemies in the order of the numbers in the json list every tick rate. An example of the json file can be seen below:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/138426092/7c867357-8cad-4843-ab3e-a480667d8664)


## Usage

The contents of the spawner can only be changed in the spawner component. So to change the types of enemies and spawn delays it will have to be changed in the initialisation in the `SpawnerComponent` class.

## Future development

In Sprint 4 the spawner will look to have the ability of adjusting its enemies to spawn and the spawn delay by accessing a config. Which will make it easier for the game dev to change the game difficulties depending on the map configurations. And since the spawner contents determine the difficulty of the stages, it will be better for the game dev to adjust the map configs and the spawner to read the configs and spawn the enemies that correspond to the configurations.
