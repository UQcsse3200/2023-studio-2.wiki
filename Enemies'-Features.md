# Overview
Responsible for enemy movement, skins, spawning and damaging other entities (such as player, extractors, ship). Enemies may have attack methods that change between planets and spawning speeds may be variable (linear difficulty, exponential difficulty, etc.)

## Enemy Types
Enemies can have two different types:
- `EnemyType.Melee` Melee enemies will only damage entities when they collide with the specific entity they target.
- `EnemyType.Ranged` Ranged enemies will fire a projectile when they get within a set distance where the projectile will deal damage when it collides with the target entity.

## Enemy Behaviours
Enemies can also have two different behaviours:
- `EnemyBehaviour.PTE` PTE stands for Player-Targeting-Enemy which means the enemy will prioritise the player over other targetable entities on the game area. If the player becomes invisible then the enemy will target the next priority
- `EnemyBehaviour.DTE` DTE stands for Destructible-Targeting-Enemy which means the enemy will prioritise destructible entities like extractors and turrets. If there are no extractors or turrets in the game area the enemies will then target the player.

# How to spawn enemies

# Enemy functionalities

## Enemy Animations
Each specific enemy animation was retrieved online with free copyright access and usages.  
The followings are some examples on animation sequence for base melee enemy: 
<p align="center">
  <img width="600" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/066bd1ba-24e2-4d05-be2b-0c1328f56865">
</p>
To achieve a moving image, the animator components were set to loop through this sequence at 0.05 - 0.3f/second. 

### Animation Implementation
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

## Audio


## Tasks
### Task interactions
![image](https://github.com/UQcsse3200/2023-studio-2/assets/113686544/deaefdbe-d5bb-4ae0-b1e8-858c894d2422)

### ShootTask (Sprint 1)
<p>
The shoot task  launches a projectile from the owner entity towards a designated target entity. The task's constructor accepts the target enemy as its sole parameter. Once initiated, it uses the target location vector to generate a projectile within the projectile factory. The spawn point of the projectile is then calculated using the owner entity location. If the target entity is above the owner it will be fired up 1 grid point on the y axis from the owner entity's location, otherwise it will be spawned at the owner location. The spawn point is then used to spawn the projectile into the game area.
</p>
<p>
Example use:
<p align="left">
<img width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/38565bc0-6782-4bc0-8a64-39be778dc860">
</p>
</p>

### AimTask (Sprint 1)
<p>
Aim task causes the enemy to wait and shoot after designated time intervals when added to an enemies aiTaskComponent. It takes in a wait time, target and range parameter. Once this task is started it creates a shoot task utilizing the target entity and wait task utilizing the wait time parameter. The task then continuously cycles through the wait task and shoot task when active.
</p>
<p>
Example creation and adding to aiComponent:
<p align="left">
<img width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/2931d39a-19c4-45ea-9bbb-08324da5c1aa">
</p>
</p>

### ChaseTask (Sprint 1)
<p>
The chase task was adjusted so it has a shootDistance parameter. This is the distance from where ranged enemies will stop to shoot at the target. This was implemented by setting the base shootDistance to 0 so that this addition will not affect the instances where the original chase task was already used. A new constructor was made which takes in a shootDistance variable and will adjust the base distance accordingly.
</p>

# Sprint 2
## New Boss PTE: Knight


<table style="width:100%"align="center" >
  <tr>
    <th>Attack</th>
    <th>Running</th>
    <th>Idle</th>
    <th>Death</th>
  </tr>
  <tr>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/9220ff3a-61a7-4b8f-87b3-2afbd6477dc3"></td>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/71f3daf9-bd2d-45f1-8977-b34f5f8c21a1"></td>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/936ae0b3-6930-44e8-bfca-bbdf6812c31e"></td>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/d2cf1cd4-d857-4931-983c-a71e00fd4165"></td>

  </tr>
</table>
Animations for all new enemies sprites are rendered the same as the base enemy. 

## Range PTE
<p align="center">
<img align="center" width="900" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/8d2ea541-7445-46e7-91a4-e4a68bfe7a08">
</p>

## Melee DTE: RoboMan
<p align="center">
<img align="center" width="900" src="https://github.com/UQcsse3200/2023-studio-2/assets/140381186/eacdd8e1-c078-4761-b57f-712e33fe98c1">
</p>

## Upgraded animation render: 
<p align="center">
<img align="center" width="900" src="https://github.com/UQcsse3200/2023-studio-2/assets/140381186/13ea3819-fb24-41e4-9bb7-697e85faf1b2">
</p>
Player position dictates the direction that the enemy is facing. This applies for chasing, attacking and standing animation. The new animation controllers loop through different sequences for both left and right motions to give the effect that the enemy is actively tracking the player. 

The enemy direction is calculated using the getDirection() method and the animations are triggered  respectively. 
Example: HitBoxComponent();
<p align="left">
<img align="center" width="400" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/991d2f74-3a93-45c6-bfca-03b7819cc889">
</p>

## Boss Special Attacking 
The Boss has one special attack which activates when its health is 50% or below. It will trigger one Bloom of projectiles (Multiple Projectiles expanding outward). The projectiles used are reused entities and assets from the Projectile Entity, refer to Projectile Entities ([Link](https://github.com/UQcsse3200/2023-studio-2/wiki/Projectile-Entities)). Once player or structure comes into contact with projectile, it deals damage and explodes.

Boss Task
The Boss Task class controls all actions of the Boss, including Movement and Attacking, and Special Attack. Acting like a controller, the Boss Task controls what Task is active for the Boss, and allows for multiple actions to act out when required.

Example: Changing Boss current actions (BossTask)
<p align="left">
<img align="center" width="600" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/ae96a4b4-94e7-4dab-861a-0ef17a7772d3">
</p>

Boss Special Attack
<p align="left">
<img align="center" width="1000" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/f34f7987-941c-4948-afbe-2827938e2504">
</p>

Release one instances of projectiles, where all directionality of projectiles are predetermined through calculations to form a circle.

Example: Calculating direction for all projectiles (SpecialAttackTask)

<p align="left">
<img align="center" width="600" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/b6e26f95-db0e-441b-b869-24d8dd2bdad4">
</p>

## Run Task
The run task takes in a target entity, run distance and priority as parameters. The task then calculates the distance between the owner entity and target entity. If this distance is below the run distance parameter, the priority is set to the given priority. When active, it will change the speed of the entity and then calculate a new vector position for the entity to run to based on the position of the target with respect to the owner entity. Upon stopping, the entity speed is then set back to the previous speed.

## Dropping Mechanic 
AT death enemy entity drop a random power potion
https://github.com/UQcsse3200/2023-studio-2/assets/138426092/8fa3407f-19f5-49aa-a826-eb187dfee554

# Sprint 3
## Final boss Guardian 


<table style="width:100%"align="center" >
  <tr>
    <th>Variance 1</th>
    <th>Variance 2</th>
    <th>Variance 3</th>
  </tr>
  <tr>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/e253d4f2-c2f4-4317-9ffc-247876e299a7"></td>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/2edf62e5-7ef9-485f-9d1d-a60c2e44dace"></td>
    <td><img width="220" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/a6df0037-4061-48cb-b581-d31331444aca"></td>
  </tr>
</table>


## Melee (Chain)
<p align="center">
<img align="center" width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/138a5af8-62c3-4e52-9598-defb6de01fc2">
</p>

## Enemy New Features

### Bosses

#### Spray task:
This task replaces the current chase task where enemy fire bullets that split and spray in multiple directs making it challenging to dodge compare to the original single firing mode 
<p align="center">
<img align="center" width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/bd83d547-8701-40f8-be79-675ef0003559">
</p>

https://github.com/UQcsse3200/2023-studio-2/assets/138426092/20c02012-f308-4b1d-a397-7f79d5f63595

#### God task:
This task involves firing bullets in a sequential manner with incrementing angles to create a spiraling effect. 

<p align="center">
<img align="center" width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/d608db3e-a910-4dd0-ab3a-b2b3b0d6af16">
</p>

https://github.com/UQcsse3200/2023-studio-2/assets/138426092/73e5418d-9f3d-4bd9-a53a-47a0a0e92700



#### Invisibility

https://github.com/UQcsse3200/2023-studio-2/assets/138426092/38634e6c-ea95-4c96-ba8b-1c329f6657d2

## Summoner 
This feature allows an enemy to sumons multiple enemies. It ill keep spawning more enemies unless itself is killed by the player.
#### Spawn task:
The spawnTask takes in target entity as its sole parameter when being initialized. This will be the target for entities spawned within the task. The task then spawns in enemies using the spawnEnemy function. This function can take in 0, 1 or 2 entities as parameters. The function then takes the entities and spawns them either to the left or right of the owner entity.
#### Spawn Attack Task:
The SpawnAttackTask takes in wait time, target entity and priority as parameters. The wait time is the time to wait between spawning entities.  The target is the target entity to use when spawning in the additional entities. And the priority is the priority of the task. The task maintains an array list containing all entities which have been spawned using the SpawnAttackTask. The entities are created and added to the list then passed on to the SpawnTask which handles spawning the entities into the game. Once the maximum number of entities has been spawned (currently 2), the task constantly checks and removes all dead entities from the list. If the list then contains less the maximum number of entities, a new one will be created, added to the list and spawned in.

<p align="center">
<img align="center" width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/138426092/e4882c46-e27b-4346-b3ae-82df326a133b">
</p>

https://github.com/UQcsse3200/2023-studio-2/assets/138426092/24228470-bbe9-4494-8140-015b0ef39ba7

# Future Development
- bug fixes
- animations and audio for a better gaming experience















































