# Entity Configuration files
No testing will be performed on the EntityConfig classes, as there is no functionality explicitly defined in this function.

# Map Configuration files
The map configuration files need 
The `LevelConfig.getTextures()` and `GameAreaConfig.getTextures()` methods all need to be tested and have their tests updated as the attributes being stored in these Configuration classes are changed. This testing has been completed in sprint 2.

Note that at this time we are unable to test `AreaEntityConfig.getAllConfigs()` as it requires testing that all public fields are returned in a list. This will be further investigated in sprint 3.

# MapGameArea
The `MapGameArea` has to be tested by writing tests for each of the methods in the game area to ensure that the config file is being loaded appropriately and the function is dealing with edge cases appropriately. i.e. if a certain property is null in the config file what is the expected behaviour and does it crash? This will be tested in sprint 3.

# Factories
All `Entity` factories need to be tested to ensure that the config class being passed as a parameter to the factory is appropriately reflected in the Entity that is returned. This testing has been completed in sprint 2.   

### [Factory Testing Plan](Config-Factories-Testing-Plan)