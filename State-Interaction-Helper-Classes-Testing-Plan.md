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

## Methodology:

### SetUp:

### Test Case 1: 

**Objective:**

**Steps:**

## Dependencies: