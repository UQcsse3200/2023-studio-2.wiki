# Introduction:
Powerups play a large role in the game dynamics and must be tested thoroughly, therefore `PowerupFactory` and `PowerupComponent` have been tested in accordance with the following testing plan:

# Test Plan for PowerupFactory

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


***


# Test Plan for PowerupComponent

## Objective:

To validate the correct behavior of various power-up effects in the `PowerupComponent` class ensuring:
- The health power-up effectively sets an entity's health to full.
- The speed power-up properly sets an entity's speed.
- The get and set operations for power-up type and duration are accurate.

## Methodology:

### **Test Case 1: testApplyHealthEffect**

**Objective:** To validate the effect of a health power-up on an entity's combat stats.

**Steps:**
1. Mock necessary components and services.
2. Create a health power-up component.
3. Apply the power-up effect on a mock player entity.
4. Validate that the player's health is set to full (100).

### **Test Case 2: testApplySpeedEffect**

**Objective:** To validate the effect of a speed power-up on an entity's player actions.

**Steps:**
1. Mock necessary components and services.
2. Create a speed power-up component.
3. Apply the speed effect on a mock player entity.
4. Ensure that the player's speed is set to (5, 5).

### **Test Case 3: testGetType**

**Objective:** To validate the retrieval of the type of power-up component.

**Steps:**
1. Create health and speed power-up components.
2. Validate that the type retrieved from each component is accurate.

### **Test Case 4: testSetType**

**Objective:** To validate the ability to change the type of a power-up component.

**Steps:**
1. Initialize health and speed power-up components.
2. Set a new type for each component.
3. Validate that the newly set type is retrieved accurately.

### **Test Case 5: testSetDuration**

**Objective:** To validate the ability to set the duration of the power-up effect.

**Steps:**
1. Create a health power-up component.
2. Set different durations for the power-up effect.
3. Ensure that the set duration matches the retrieved value.

### **Test Case 6: testGetDuration**

**Objective:** To validate the retrieval of the duration of the power-up effect.

**Steps:**
1. Initialize a health power-up component and set a duration.
2. Validate that the retrieved duration is accurate.

## Dependencies:
- The `PowerupComponentTest` class relies on external libraries like `libGDX` for game-related functionalities.
- Mocking frameworks such as Mockito are essential for simulating real-world interactions.