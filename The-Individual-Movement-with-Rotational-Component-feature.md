## Description
The Individual Movement with Rotational Component feature empowers the companion entity with unique and individualized movement patterns using a rotational component. By incorporating this feature into the CompanionActions component, the companion gains the ability to move freely across the game world, allowing for enhanced exploration and engagement with the player.

## Usage
###  Constructor 
`CompanionActions companionActions = new CompanionActions();`

### Methods
_void move(Vector2 direction):_ Moves the companion in a given direction.

_void stopMoving():_ Stops the companion from moving.

_void update():_ Updates the companion's movement and speed based on user input.

_boolean isMovementKeyPressed():_ Checks if any movement keys are pressed.

_void updateSpeed():_ Updates the companion's movement speed.

_void create():_ Initializes the companion's behavior and event listeners.

### Dependencies
_PhysicsComponent:_ Manages the physics simulation of the companion entity.

_Entity:_ Represents the companion entity and facilitates interactions.

_Vector2:_ Provides vector operations for position calculations.

_ServiceLocator:_ Manages game resources and services.

## Implementation Details
The Individual Movement with Rotational Component feature introduces a more advanced movement system for the companion entity. The walk() method allows the companion to move in a given direction, providing a greater degree of control over its movement. The stopMoving() method halts the companion's movement, ensuring smooth and controlled navigation.

The movement/keyboard input is monitored because the companion is automatically drawn to the player whenever it is not being manually moved. So, there is an additional component - FollowEntity - which is being called every update and listening to if the companion is moving or not.
https://github.com/UQcsse3200/2023-studio-2/wiki/FollowEntity


By implementing these features, the Individual Movement with Rotational Component feature enhances the companion's interaction with the player, offering dynamic movement options and engaging gameplay.

## UML Diagram

Included a UML class diagram that visualizes the relationships between classes and components involved in the Individual Movement with Rotational Component feature. This diagram provides an overview of how the rotational component, physics management, and user input contribute to the companion's individual movement behavior.

<img width="473" alt="Screenshot 2023-08-31 at 1 31 18 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/95918733/a846a2c9-5702-48f5-a259-4bb828244000">