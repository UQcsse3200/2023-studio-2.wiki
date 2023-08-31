# Introduction:
The State Interaction Helper Classes consisting of the `GameStateObserver` and `GameStateInteraction` are essential components due to being the point of interface with the game and the stored game state data. As a result, it is vital to ensure it behaves as expected.

# Test Plan for GameStateInteraction:

## Objective:
The objective is to validate the game state interaction to ensure it modifies the game state appropriately by ensuring:
* When new data is added in a key-value pair, the game state reflects this change.
* When accessing data by a key the most recently saved data is returned.
* Custom updating methods behave as expected to modify data without overwriting it.

## Methodology:
### SetUp (BeforeEach):
* A new `GameState` is created to store all the data and reflect changes.
* A `GameStateInteraction` instance is generated to test.

### Test Case 1: testPutData 

**Objective:**

**Steps:**

### Test Case 2: testPutData 

**Objective:**

**Steps:**

### Test Case 3: testPutData 

**Objective:**

**Steps:**

### Test Case 4: testPutData 

**Objective:**

**Steps:**

## Dependencies:



# Test Plan for GameStateObserver:

## Objective:
The primary objective is to verify the functionality and behavior of the GameStateObserver.

## Methodology:

### SetUp (BeforeEach):
* A GameStateInteraction object and a GameStateObserver object are created.
* GameStateObserver object is set up with GameStateInteraction object.

### Test Case 1: testAddListener

**Objective:** To ascertain whether listeners can be correctly added and triggered.

**Steps:** 
* Define an AtomicInteger variable and a Listener which captures and sets this Atomic Integer value on trigger.
* Associate the listener with a key: "testListener1".
* Trigger the listener using its key, and pass an integer value.
* Validate that value captured by AtomicInteger is equal to the initially passed value.

### Test Case 2: testTriggerCallback 

**Objective:** To verify that the triggering of a callback updates the state as expected.

**Steps:**
* Define a resource name and an amount.
* Trigger the "resourceAdd" callback with the resource name and amount.
* Validate that the state has been updated correctly, i.e., the value for the key "resource/'resource name'" should be equal to the amount.

### Test Case 3: testGetStateData 

**Objective:** To validate that getting data from the state is working correctly.

**Steps:**
* Define and add two key-value pairs to the state.
* Use the keys to get the values from state via GameStateObserver.
* Validate that the retrieved values match the added values.
* Test a key not present in GameState should return null when trying to retrieve it.

## Dependencies:
* The GameStateObserverTest class is dependent on the GameStateInteraction class.
* The Listener functions associated with GameStateObserver need to be functioning correctly.
* This class also relies on Junit 5 for @BeforeEach, @Test annotations and the assertEquals function for assertions.