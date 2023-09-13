# Usage
This feature allows the companion to apply a speed boost when a specific 'b' key is pressed.
The boost implementation currently works by holding the button and stay in boost mode. In version 2, it will be a toggle.
V1:
The boost works as such. You press the boost key. We listen to LibGDX input key presses. Then, if it is true, we set the speedBoostActive variable to true, and update the current companion speed variable to be increased to the MAX_BOOST_SPEED variable. If the boost key is not detected to be pressed, we set the companion speed to be NORMAL_COMPANION_SPEED.



# Constructor

In CompanionActions constructor, we set the companion_speed to the NORMAL_COMPANION SPEED


# Methods

_void updateSpeedBoost - Two inputs, Boolean and Vector 2 float. The boolean represents if the companion is entering boost mode or not, and the Vector 2 float represents the speed in which to set the companion to.

# Dependencies

**LibGDX:** A cross-platform game development framework.

**PhysicsComponent:** A component providing physics behavior for the companion.

**ServiceLocator:** A service for resource management in the game.










