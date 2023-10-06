# Summary

1. Implemented Fuel, where each press of a movement button will reduce fuel by 1.
2. Once Fuel runs out, the press of a button will not accelerate the ship. 
3. Implemented Health, where the ship will lose health by 1 for each collision with an asteroid
4. There is a small knockback effect when the ship and an asteroid collide
5. There are no Game Over scenario yet for debugging purposes, the label on the top left will simply show current health and additional text
once health goes below or equal to 0
6. All space obstacle minigame entity creation moved to MinigameObjectFactory from ObstacleFactory in entities/factories.

# Description
Stats such as fuel and health are modified in the ShipActions class. Here, they are initialized to be fuel=20 and health=1 for 
simpler testing purpose. Acceleration by default is 1.
![image](https://github.com/UQcsse3200/2023-studio-2/assets/79640786/5a6f0363-c4d1-4658-8403-d400699a83f5)

## Fuel Mechanics
<img width="1247" alt="ship fuel indicator" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/7f8cdda5-a50a-4bda-a642-6fbe76752add">
On the top left is the indicator for the amount of fuel and health left.

<img width="1250" alt="ship fuel indicator2" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/4f3649f7-bdf3-41e8-ac4b-c36c441b27d1">

* After pressing movement keys, the ship will lose fuel.

<img width="482" alt="FlyShipAction" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/95bb57c1-5d64-4156-80c1-9891b1e69fa7">

* Pressing movement keys will trigger the fly() method, which will reduce fuel by 1 for each trigger.
* Once fuel reaches 0, the noFuel() method will be triggered instead, including subsequent press of movement keys, 
preventing the acceleration of the ship

<img width="541" alt="Newsprint3methods" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/52e4fea2-e15f-4f7a-a7a7-479339f3aae7">

* noFuel() and other fuel/health update method will call their respective events

<img width="634" alt="Newsprint3methodsStatDisplay" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/bcbfb611-c14d-4ca9-9b15-66c19f020a29">

* The events will trigger relevant methods in ShipStatDisplay, which in turn will change the top left display of ship Stats

## Health and Collision Mechanics
Ship will lose health when Hitbox Component of the ship collide with Hitbox component of the asteroid

<img width="1250" alt="shipCollidelose" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/ec0fd661-4a01-4983-b127-b8f991c2597c">

* In addition to losing health (health will reduce by 1 and label will display new text as shown above in Fuel Mechanics), a knockback effect will be
applied to the ship, as can be seen in the image above.

 


## Components for collision

1. SpaceCollideDamageComponent
* Added to Asteroid Entities with Hitbox Component
* Detect Hitbox with the specified physicsLayer, ideally the Ship entity with ShipActions component
* Once collision with target Hitbox detected, obtain Ship Entity and triggers onCollisionStart to process collision actions
* Calls ShipActions class's hit() to update health of Ship and apply a knockback by linearImpulses to the Ship entity
