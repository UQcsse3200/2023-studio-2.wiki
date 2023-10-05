## Overview
This test plan covers unit testing for the `InitialScreen` class in the game. The purpose of these tests is to ensure that the `InitialScreen` class behaves as expected, particularly with regard to asset loading and screen rendering.

## Test Environment
The tests will be conducted in a headless environment using a mock application instance.

## Test Objectives
1. Verify that asset loading in `InitialScreen` works correctly.
2. Confirm that rendering and resizing methods in `InitialScreen` function as expected.
3. Ensure that specific assets are loaded as intended.

## Test Cases

### Test Case 1: `testInitialScreenAssetLoading`
**Objective:** Verify that asset loading in `InitialScreen` is functioning correctly.

**Test Steps:**
1. Create an instance of the `InitialScreen` class.
2. Simulate rendering and resizing operations.
3. Verify that specific assets are loaded as expected, e.g., "images/menu/InitialScreenBG.png."

### Test Case 2: `verifyAssetLoaded`
**Objective:** Ensure that the `verifyAssetLoaded` method correctly verifies the loading of assets.

**Test Steps:**
1. Call the `verifyAssetLoaded` method with known loaded and unloaded assets.
2. Verify that the method correctly identifies loaded assets and prints appropriate messages.


<img width="459" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/858d6950-4b8d-4506-88e0-d253e3f60b97">

## Mock Objects
- `Application` (Mock): Used to simulate application behavior.
- `GdxGame` (Mock): Represents the game instance.
- `ResourceService` (Mock): Simulates resource loading.
- `ServiceLocator` (Mock): Facilitates service registration and retrieval.

## Test Setup
Before running the test cases, the necessary mock objects will be created and configured to isolate the `InitialScreen` class.

## Conclusion
This test plan ensures that the `InitialScreen` class, responsible for asset loading and screen rendering behaves as intended. This ensures that the screen is correctly set up for use in the game by simulating various scenarios and verifying asset loading.

## Contributors 

- [Jival](https://github.com/JivalX)
