**Overview:**
Responsible for enemy movement, skins, spawning and damaging other entities (such as player, extractors, ship). Enemies may have attack methods that change between planets and spawning speeds may be variable (linear difficulty, exponential difficulty, etc.)

# Enemy Types
Enemies are constructed by four different types:
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/d410aa9e-437c-4d6c-9d70-9940d808d34a">
</p>
Enemies can be created from enemy factory:
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/ac139ab7-f3f0-4b09-b13c-1ef170348695">
</p>
<p>
This function takes in the targetable list for enemies, enemy type and enemy behavior. Using the config file, enemy stat and asset is loaded into the game for that chosen configuration.
</p>
Config: Enemy type: Melee  Behaviour: DTE 
</p>
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/a9973efc-6693-4dde-9580-c2fbdb1f8663">
</p>

# Enemy Behaviours
<p>
Two targeting systems are destructible targeting (DTE) and player targeting (PTE). These were made in by modifying the original chase task  in combination with collision physics and the new touch to attack components of the enemies. 
</p>
Possibles behaviours below:
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/3a61b976-1dbd-4962-ade7-67c9f539c9d9">
</p>
<p>
Enemies can also have multiple targeting types, and priority factor,view distance, max chase distance and max shooting distance(ranged). With this we can slightly manipulate enemy behavior in game.
</p>
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/afe91075-86dc-445e-9d85-509720dbf147">
</p>

# Enemy Animations
Each specific enemy animation was retrieved online with free copyright access and usages.  
The followings are some examples on animation sequence for base melee enemy: 
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/066bd1ba-24e2-4d05-be2b-0c1328f56865">
</p>
To achieve a moving image, the animator components were set to loop through this sequence at 0.05 - 0.3f/second. 

## Animation Implementation
Different types of animation can be added to an animator which is then attached to an enemy entity object 
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/ecb289a6-8c46-40a1-8617-d9da59fc0bc9">
</p>
Specific animations are triggered by a listener
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/56514cc7-1561-4328-8125-48713779a420">
</p>
Trigger: 
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/24900cfb-a132-4347-bb22-16682f1bcc77">
</p>
Autonomous enemy animation triggers with moving direction:
<p>
- This includes standing, moving left and right.(Modified version of wandering task)
</p>
Other currently available actions and not limited to: :
- Death
- Attack
- Explode (used for bullet entity)
This animator component can be reused for all enemies that will be created later including adding a larger variety of animations. 
</p>
Further development for animations:
4 directionals
Larger animations pool
Complex and interactive animation with surrounding objects
Bullets: 
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/b64be75f-d3ec-4b7d-a654-f6e993ed5066">
</p>

# Tasks

## ShootTask
<p>
The shoot task  launches a projectile from the owner entity towards a designated target entity. The task's constructor accepts the target enemy as its sole parameter. Once initiated, it uses the target location vector to generate a projectile within the projectile factory. The spawn point of the projectile is then calculated using the owner entity location. If the target entity is above the owner it will be fired up 1 grid point on the y axis from the owner entity's location, otherwise it will be spawned at the owner location. The spawn point is then used to spawn the projectile into the game area.
</p>
<p>
Example use:
<p align="left">
<img width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/38565bc0-6782-4bc0-8a64-39be778dc860">
</p>
</p>

## AimTask
<p>
Aim task causes the enemy to wait and shoot after designated time intervals when added to an enemies aiTaskComponent. It takes in a wait time, target and range parameter. Once this task is started it creates a shoot task utilizing the target entity and wait task utilizing the wait time parameter. The task then continuously cycles through the wait task and shoot task when active.
</p>
<p>
Example creation and adding to aiComponent:
<p align="left">
<img width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/2931d39a-19c4-45ea-9bbb-08324da5c1aa">
</p>
</p>

## ChaseTask
<p>
The chase task was adjusted so it has a shootDistance parameter. This is the distance from where ranged enemies will stop to shoot at the target. This was implemented by setting the base shootDistance to 0 so that this addition will not affect the instances where the original chase task was already used. A new constructor was made which takes in a shootDistance variable and will adjust the base distance accordingly.
</p>

# Future Development
- Story focus, changing design and theme
- Communicating with story team
- Ranged boss
- Animation for interactions
- Enemy that debuffs player ( weaken player)
- More robust, harder to predict attacking pattern
- Special unique ability for enemies. 
- Enemy hitting animation aims at their target