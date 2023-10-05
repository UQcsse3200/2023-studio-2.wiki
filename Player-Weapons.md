# Overview:
Player Weapons allow the player to deal damage, the player uses weapons be pressing mouse 1 (left click) in any direction of the player. 

# Implementation
## Config implementation:
Weapons are configured through a config file which holds:
 - appearance file paths such as holding sprite and animation atlas and animation type
 - movement variables such as weapon speed and number of projectile
 - usage variables such as ammo consumption and cooldown

## Movement implementation:
Weapons are implemented as entities and generated using an associated config values along with a specified weapon controller component. `WeaponControllerComponenent` is an abstract class that implements common function shared between all weapons such as base variables, a create function, an update loop, an add animations function and a despawn function.
Along with this are six abstract functions that control the weapon. Three are called to initiate the weapons: rotation, position, animation. And another three are called every tick to update the weapons: rotation, position and animation.

Concrete weapon controllers inherit the base class and override these methods to implement weapon specific behavior.
Additionally child classes can implement additional variables to control the weapons movement, this can be to implement features such as gradually rotation or acceleration, or a player tracker variable to have the weapon follow the players movement.

## Other Components Functionality:
Along with the control component each weapon makes use of  combat stats component to deal damage and a sound component to play sounds defined in the config file (currently no sounds implemented).

If a weapon specific component is required this is to be added in the create function of the controller component to prevent the attack factory having any weapon specific code except the definition of the controller component.

## Usage implementation:
Each time the player attacks an array of Entity integer pairs are generated from the attack factory, each entity is a weapon and each pair is a time delay for the attack to be spawned. This allows for sequence attacks to be made such as a swarm of missiles that fires multiple missiles over a few seconds all in one attack.
Each attack is given a sequence number, this allows for sequence attacks to have well defined behavior.

Weapon ammo is implemented in the players inventory component which holds a max ammo, current ammo and a cooldown for each slot. With ammo usage for an attack being defined in a config file. The player is unable to use an attack if it would make their ammo negative or if their cool down has not fully reset for the current swap. A cool down for a slot is only decreases if the player has that current slot equipped.

Weapons in the Game:
There are currently 3 melee weapons. For the most part these weapons travel 90degrees offset to the attack direction to form a swing arc and make use of a swing animation. Except for the bee sting weapon which is 8 swords is a burst sequence.

There are currently 6 Ranged weapons, two boomerangs with travel at an initial 45 degree offset to the click direction before wrapping back around to the player. A sling shot which is straight line stone shooter. A grenade which travels in an arc and explode which it reaches the end of its arc. A homing missile which tracks the players cursor and explodes upon impact or when its duration runs out. And a swarm missile launcher which launches a swarm of missiles roughly in the direction of the player click, these missiles also accelerate.
