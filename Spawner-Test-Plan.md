# Introduction:
Spawner Component was created to have a real-time spawner that spawns desired enemies in waves. The `SpawnerComponent` was tested in accordance with the following testing plan:

# Test Plan for SpawnerComponent

## Objective:

To validate that the Spawner is spawning in enemies

## Methodology:

### **Test Case 1: testSpawnEnemies**

**Objective:** To validate the spawner spawning the correct number of enemies.
**Steps:**
1. Create testing values for the amount of enemies to spawn.
2. Ensure that enemy spawn count is 0 after the spawner completes its spawning.

### **Test Case 2: testUpadte**

**Objective:** To validate the update function in the component.

**Steps:**
1. Create an SpawnerComponent named spawner.
2. Simulate the spawner to stop spawning enemies by setting enemies to spawn as 0.
3. Ensure that the update function correctly updates the spawner.

### **Test Case 3: testSpawnEnemy**

**Objective:** To validate the spawner spawns the correct enemy.

**Steps:**
1. Create an SpawnerComponent named spawner.
2. Create a mock spawner entity.
3. Insert the test enemies to spawn by the spawner.
3. simulate the spawner and check for correct functions used and see if the enemies that spawn have the correct type.