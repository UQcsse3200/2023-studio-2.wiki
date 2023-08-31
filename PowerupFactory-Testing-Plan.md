# Test Plan for PowerupFactoryTest class
## Introduction:
The PowerupFactoryTest class is designed to test the functionality of the PowerupFactory, which is responsible for creating powerup entities within the game. Powerups, such as health and speed boosts, play a large role in the game dynamics and must be tested thoroughly.

## Objective:
To validate the correct creation and behavior of powerup entities by the PowerupFactory ensuring:

* Powerup entities are successfully created and are not null.
* Powerup entities created have the expected type, whether it's a health boost or speed boost.
## Methodology:
### Setup (BeforeEach):

* Initialize necessary services and resources needed for testing using ServiceLocator.
* Register the EntityService and PhysicsService using the ServiceLocator.
* Create a new ResourceService instance and load powerup textures (health and speed) from specified paths.

### Test Case 1: testCreateHealthPowerup
**Objective: To verify the creation of a health powerup entity.**

**Steps:**
* Use PowerupFactory to create a health powerup entity.
* Extract the PowerupType from the created powerup entity.
* Check that the created powerup entity is not null.
* Validate that the powerup entity type is HEALTH_BOOST.

### Test Case 2: testCreateSpeedPowerup
**Objective: To verify the creation of a speed powerup entity.**

**Steps:**
* Use PowerupFactory to create a speed powerup entity.
* Extract the PowerupType from the created powerup entity.
* Check that the created powerup entity is not null.
* Validate that the powerup entity type is SPEED_BOOST.

**Assumptions:**
* The ServiceLocator class works correctly and has been previously tested.
* The PowerupComponent class has methods and behavior that are correctly implemented.
External extensions such as MockitoExtension and GameExtension have the expected behavior.

## Dependencies:
The test class relies on external resources such as images (images/healthpowerup.png and images/speedpowerup.png).