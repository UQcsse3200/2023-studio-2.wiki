# Summary

1. Implemented Fuel, where each press of a movement button will reduce fuel by 1.
2. Once Fuel runs out, the press of a button will not accelerate the ship. 
3. Implemented Health, where the ship will lose health by 1 for each collision with an asteroid
4. There is a small knockback effect when the ship and an asteroid collide
5. There are no Game Over scenario yet for debugging purposes, the label on the top left will simply show current health and additional text
once health goes below or equal to 0
6. All space obstacle minigame entity creation moved to MinigameObjectFactory from ObstacleFactory in entities/factories.
Additional stuff added in Sprint 4:
1. Retry button
2. Access minigame through SpaceNavigationScreen
3. Assets moved to assets/levels/obstacleGameAssets.json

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

<img width="669" alt="asteroidentitycreafac" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/a0f61100-c3b2-42df-993e-712d80eb9d9e">

* To have collision, the component SpaceCollideDamageComponent has to be added to the asteroid entities in the MinigameObjectFactory,
with Hitbox Component and PhysicsComponent as prerequisites. 
* When creating a new SpaceCollideDamageComponent, the layer for the Hitbox component to detect the Ship entity 
has to be set to PhyiscsLayer.SHIP while the float number 0.5 is used to specify the knockback force

<img width="627" alt="asteroidentitycolDetecc" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/1340b922-5b4f-4b33-bcf0-b890619553cc">

* Once collision is detected, hitOnce method will be called and handle the collision interaction, including

1. Calling the ship entity's ShipActions hit() method
2. Apply a knockback force on the ship


# Additional Stuff added in Sprint 4
## Retry Button
<img width="1252" alt="retry1" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/4fc9b468-187c-455f-a90e-04792e46f4a1">

* The retry button is on the top right. Once clicked, the minigame will restart with a new map
(mainly new distribution for asteroids, enemies and exit goal)

<img width="632" alt="retrydisplay" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/7a54e0b8-249f-403c-a26d-3d96e417b670">


* The button is created in components/maingame/ReturnToPlanetDisplay addActors() method

<img width="661" alt="retryobsta" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/c9114749-a229-4e1e-a8bf-eb64a522a1df">

* Once "restart" is triggered, it will call the ObstacleMiniGameActions restartGame() method



## Access Minigame Through SpaceNavigationScreen
* A button on the top left right corner can open the space minigame. The first idea about this implementation of this is spawning the minigame right after the use decide to move to next planet. However, the minigame was too laggy with this implementation and hard to control the ship. Therefore this was fixed into an optional mechanism, if player want to play the minigame they can click on the button. Complete the minigame will help players to move on the next planet. 

<img width="1252" alt="ship button press" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/a1de26b0-227e-463a-b510-0d40c5448418">

1. First, press "F" key on keyboard near the ship

<img width="1188" alt="ship nav button" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/f465c592-70e9-4ad2-9b95-53f27e52355c">

2. Enter the space navigation screen, the top right will be the space minigame button. Press it and play the space minigame

<img width="1251" alt="ship exit" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/c76a467b-041b-477a-858b-e0e0d016dac6">

3. Find the exit goal (by distance indicator on the bottom of screen), enter the exit goal to complete the minigame

<img width="852" alt="ship new game" src="https://github.com/UQcsse3200/2023-studio-2/assets/79640786/523faa23-fce9-4b75-b90f-e11b8e2c548c">

4. Once the minigame is completed, the player will move on to the next map


* Movement Buttons Reminder: WASD for movement and (Not recommended in current laggy state) "B" for break, "V" for release break.
* Current fuel is adjusted to be 1000 for lowering the difficulty (required in current laggy state of the game)



## Assets
* Assets moved to assets/levels/obstacleGameAssets.json, which can be accessed by FileLoader loading into game/areas/map_config/MiniGameAssetsConfig.java