# Introduction:
Player inventory was implemented to make it easier for the player to use different weapons. Moreover, it also makes updating the player's weapon details easier when the player uses the skill tree to upgrade weapons. The `InventroyComponent` was tested in accordance with the following testing plan:

# Test Plan for InventroyComponent

## Objective:

To validate the correct behaviour of the inventory after pressing down number keys (1/2/3) and the tab in the `InventroyComponent` class by ensuring:
- The correct inventory slot is activated when the player switches weapons.
- The correct weapon types are obtained and updated according to the active inventory slots.

## Methodology:

### **Test Case 1: testGetEquipped**

**Objective:** To validate active weapon slot.
**Steps:**
1. Create an InventroyComponent named inventory.
2. Ensure that correct information is passed when asked for an active weapon slot

### **Test Case 2: testSetEquiped**

**Objective:** To validate activation of specific weapon slots.

**Steps:**
1. Create an InventroyComponent named inventory.
2. Simulate activation of different weapon slots using `setEquipped`.
3. Ensure that the correct slot has been activated.

### **Test Case 3: testCycleEquiped**

**Objective:** To validate cycling through weapon slots.

**Steps:**
1. Create an InventroyComponent named inventory.
2. Set the active slot to 3 using `setEquipped`.
3. Simulate cycling through weapon slots using `cycleEquipped`.
4. Ensure that the correct slot has been activated.

### **Test Case 4: testGetEquippedType**

**Objective:** To validate cycling through weapon slots.

**Steps:**
1. Create an InventroyComponent named inventory.
2. Set the active slot to 3 using `setEquipped`.
3. Simulate getting the type of active weapon using `getEquippedType`.
4. Ensure that the correct weapon type has been returned.

### **Test Case 5: testGetEquippedType**

**Objective:** To validate the weapon type returned for the active weapons slot.

**Steps:**
1. Create an InventoryComponent named inventory.
2. Set the active slot to 3 using `setEquipped`.
3. Simulate getting the type of active weapon using `getEquippedType`.
4. Ensure that the correct weapon type has been returned.

### **Test Case 5: testChangeEquippedType**

**Objective:** To validate weapon type upon updating active weapon.

**Steps:**
1. Create an InventroyComponent named inventory.
2. Set the active slot to 3 using `setEquipped`.
3. Simulate changing the type of active weapon using `changeEquipped`.
4. Ensure that the correct weapon type has been returned.
