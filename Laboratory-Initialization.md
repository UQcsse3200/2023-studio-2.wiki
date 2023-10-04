# Overview
[Laboratory](https://github.com/UQcsse3200/2023-studio-2/issues/175) create a Laboratory for the player and companion to access and spawn different powerups to assist the player.

# Design
Laboratory asset was selected to fits the overall [Game Design](https://github.com/UQcsse3200/2023-studio-2/wiki/Game-Design-Document-%E2%80%90-Studio-2-Escaping-Earth) objective.
![laboratory](https://github.com/UQcsse3200/2023-studio-2/assets/140630788/318a8d54-4e48-4a35-81bb-c2d211ae3b86) 

## 
# Gameplay
When a player or companion approaches a powerup and presses `M` key, the lab window pops up. player can spawn particular powerups through this lab window.

# Usage

## Initialisation:
1. Initialise a new `LaboratoryFactory`
2. Addition of physics components.
3. Toggle the lab window.

Example:
```java
 Entity laboratory = new Entity()
                .addComponent(new TextureRenderComponent(config.spritePath))
                .addComponent(new ColliderComponent().setLayer(PhysicsLayer.LABORATORY))
                .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
                .addComponent(new HitboxComponent().setLayer(PhysicsLayer.LABORATORY))
                .addComponent(new CombatStatsComponent(4, 0, 0, false));
```
Spawn Laboratory:
```java
 private void spawnLaboratory(){
        LaboratoryConfig laboratoryConfig = mapConfig.areaEntityConfig.getEntity(LaboratoryConfig.class);
        if (laboratoryConfig !=null){
            Entity newLaboratory = LaboratoryFactory.createLaboratory();
            spawnEntityAt(newLaboratory, laboratoryConfig.position, true,false);
        }
    }
```

#UML

![chatuml-diagram](https://github.com/UQcsse3200/2023-studio-2/assets/140630788/26032ad9-a881-4926-a97e-bd74dcc3f201)
