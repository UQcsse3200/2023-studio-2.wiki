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

## Proectile

# Components

## ProjectileAttackComponent
