# Overview 
The Basic Player Tracking feature enables the companion entity to perform basic movement on the map while maintaining a certain distance from the player entity. This movement is achieved through the implementation of the CompanionActions component, which governs the companion's behavior. The main goal is to create a dynamic movement pattern that keeps the companion entity close to the player while preventing it from crossing over a designated point on the map.
# Usage
## Constructor

`CompanionActions companionActions = new CompanionActions();`
 
### Methods

_void walk(Vector2 direction):_ Moves the companion in a given direction.

_void stopWalking():_ Stops the companion from walking.

_void setPlayerEntity(Entity playerEntity):_ Sets the player entity reference for the companion.

_void update():_ Updates the companion's movement and speed based on user input.

_boolean isMovementKeyPressed():_ Checks if any movement keys are pressed.

_void updateFollowPlayer():_ Updates the companion's position to follow the player.

_void updateSpeed():_ Updates the companion's movement speed.

_void create():_ Initializes the companion's behavior and event listeners.

# Dependencies
_PhysicsComponent:_ Manages the physics simulation of the companion entity.

_Entity:_ Represents the companion entity and facilitates interactions.

_Vector2:_ Provides vector operations for position calculations.

_ServiceLocator:_ Manages game resources and services.

# Implementation Details
The Individual Movement with Rotational Component feature introduces a more advanced movement system for the companion entity. The walk() method allows the companion to move in a given direction, providing a greater degree of control over its movement. The stopWalking() method halts the companion's movement, ensuring smooth and controlled navigation.
![image](https://github.com/UQcsse3200/2023-studio-2/assets/140461356/ddc72344-9b6c-422f-bb4c-3a68d8e3d9a1)



