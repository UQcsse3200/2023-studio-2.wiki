## Description
A component to make one entity follow another.

## Usage
###  Constructor 
`CompanionActions companionActions = new CompanionActions();`

### Methods
_void FollowComponent:_ Set up the following speed and the entity that this entity is following

_void setFollowSpeed:_ Given a speed, adjust the following speed of the entity

_void update:_ Checks if companion is being moved. If it isn't, call MoveEntityTowardFollowingEntity

_void moveEntityTowardFollowingEntity:_ Move the entity towards the following entity

### Dependencies
_PhysicsComponent:_ Manages the physics simulation of the companion entity.

_Entity:_ Represents the companion entity and facilitates interactions.

_CompanionActions.isCompanionBeingMoved:_ Represents a bool which reveals if the entity is being moved or not

_FollowEntity_ Making sure that there actually is an entity to follow

_ServiceLocator:_ Manages game resources and services.

## Implementation Details
The follow component is currently configured for companion. It listens to the movement variable of the companion (seeing if it is being controlled).
If the companion is not moving on its own, it is drawn towards the player. This helps keep the companion close to the player, and not fall outside of the screen.

## UML Diagram
None