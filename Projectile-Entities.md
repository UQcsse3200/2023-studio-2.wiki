# Overview
<p> Projectiles allow entities to do damage from range. This range is determined by its target location. </p>

## Implementation
<p>
Projectiles are created utilizing the ProjectileFactory which  Creates a projectile entity using a target vector and shooter entity.  The target vector is the location where the bullet will be fired to, despawning upon arrival. This is done utilizing a movement task where the destination is set using the target vector. The stats for the bullet are pulled from the shooter entities config so the damage scales with the shooter's damage. The projectile entity is created and has a physicsComponent, PhysicsMovementComponent, HitboxComponent, ProjectileAttackComponent, combatStatsComponent, AiComponent and EnemyAnimationComponent . The projectile attack component is created so the projectile will explode on contact with players, walls, structures and non ranged enemies. 
</p>

<p>
After creation, the projectile can be spawned using the entity placement service. 
</p>

<p>
Example code of creating bullet and spawning in at a certain location:
</p>
<p align="left">
<img width="800" src="https://github.com/UQcsse3200/2023-studio-2/assets/113686544/38565bc0-6782-4bc0-8a64-39be778dc860">
</p>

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
