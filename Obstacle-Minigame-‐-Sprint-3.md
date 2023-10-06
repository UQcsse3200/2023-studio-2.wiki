# Summary

1. Implemented Fuel, where each press of a movement button will reduce fuel by 1.
2. Once Fuel runs out, the press of a button will not accelerate the ship. 
3. Implemented Health, where the ship will lose health by 1 for each collision with an asteroid
4. There is a small knockback effect when the ship and an asteroid collide
5. There are no Game Over scenario yet for debugging purposes, the label on the top left will simply show current health and additional text
once health goes below or equal to 0
6. All space obstacle minigame entity creation moved to MinigameObjectFactory from ObstacleFactory in entities/factories.

# Description

## Fuel Mechanic

## Components for collision

1. SpaceCollideDamageComponent
* Added to Asteroid Entities with Hitbox Component
* Detect Hitbox with the specified physicsLayer, ideally the Ship entity with ShipActions component
* Once collision with target Hitbox detected, obtain Ship Entity and triggers onCollisionStart to process collision actions
* Calls ShipActions class's hit() to update health of Ship and apply a knockback by linearImpulses to the Ship entity
