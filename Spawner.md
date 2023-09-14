**Overview:**
<p>
The Spawner is used to allow the game dev to place an enemy spawners anywhere on the map. The spawner gives the game dev the options to choose the type of enemy to spawn and the difficulty of the game by adjusting the spawn rates and the wave delays.
</p>

# Implementation
<p>
The spawner entity is created like any other structural entity in the `StructureFactory`. The entity is created with a component called SpawnerComponent, which allows the component to access the game time and update the spawner by placing the enemy onto the gamrea via the `ServiceLocator`.
</p>

# Usage
<p>
Currently (At the stage of sprint 2) the contents of the spawner can only be changed in the spawner component. So to change the types of enemies and spawn delays it will have to changed in initialisation in the `SpawnerComponent` class.
</p>

# Future development
<p>
In the future sprints (As of sprint 2) the spawner will look to have the ability of adjusting it's enemies to spawn and the spawn delay by accessing a config. Which will make it easier for the game dev to change the game difficulties depending on the map configurations. And since the spawner contents determine the difficulty of the stages, it will be better for the game dev to adjust the map configs and the spawner to read the configs and spawn the enemies that correspond to the configurations.
</p>
