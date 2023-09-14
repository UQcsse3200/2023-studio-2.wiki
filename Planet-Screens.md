In the game, each planet acts as its own independent level that gets traversed through as the player progresses. As such each planet level should be encapsulated into its own, separate, state that is independent of all other levels.      

This helps ensure that only appropriate textures and services are utilised for each planet rather than shared across all game areas even when not necessary. It also allows for the grouping of different game areas together into their own state rather than them all being together on the same screen even when they are not related to each other.    

To achieve this each Planet acts as its own screen instance that contains all the state information, services, textures, game areas, and renderer entirely independent of all other planets and their own game areas allowing compartmentalisation and modularity.
 