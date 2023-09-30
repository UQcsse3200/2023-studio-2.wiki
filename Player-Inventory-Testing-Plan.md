# Introduction:
The Player Inventory adds further levels of depth to the game by allowing the player to hold melee, ranged, and buildables in an easily accessible manner - with keyboard buttons `1`, `2`, and `3` to equip each respectively. Building from Sprint 2, an `UpgradeDisplayComponent` was created to cater to UX design principles such as ease of use and emphasis on available elements on the screen. The `InventoryComponent`and `InventoryDisplayComponent` was tested in accordance with the following testing plans:

# Test Plan for InventoryComponent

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

### **Test Case 2: testSetEquipped**

**Objective:** To validate activation of specific weapon slots.

**Steps:**
1. Create an InventroyComponent named inventory.
2. Simulate activation of different weapon slots using `setEquipped`.
3. Ensure that the correct slot has been activated.

### **Test Case 3: testCycleEquipped**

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

# Test Plan for InventoryDisplayComponent

## **Objective:**
To validate the correct behavior of the `InventoryDisplayComponent` class ensuring:
* Inventory UI components are rendered correctly.
* Weapon buttons in the inventory are associated with the correct weapon types.
* Weapons can be equipped and the UI updates appropriately.
* Table creation and updates happen as expected when weapons are equipped.

## **Methodology:**

### **Setup (BeforeEach):**
* Mock necessary components such as `EntityService`, `Entity`, `InventoryComponent`, and other necessary components.
* Create sample `WeaponConfig` and `WeaponType` for testing purposes.

### **Test Case 1: testConstructorInitialization**
**Objective:** To verify the correct initialization in the constructor.
  
**Steps:**
1. Create an instance of `InventoryDisplayComponent`.
2. Validate that the player's events are retrieved and listeners are attached.

### **Test Case 2: testEquipEvent**
**Objective:** To validate the equipping event and its effects on the UI.
  
**Steps:**
1. Trigger an equip event.
2. Validate that the table is cleared and re-populated with weapon buttons.
3. Check that the button colors update based on equipped weapons.

### **Test Case 3: testUpdateButtonTableColor**
**Objective:** To verify that the button colors change based on the equipped weapon status.
  
**Steps:**
1. Create a weapon button.
2. Invoke `updateButtonTableColor` for an equipped weapon.
3. Validate that the button's color is white.
4. Invoke `updateButtonTableColor` for a non-equipped weapon.
5. Validate that the button's color is grey.

### **Test Case 4: testMakeTableFunctionality**
**Objective:** To verify that the table is created and populated with weapon buttons correctly.
  
**Steps:**
1. Invoke the `makeTable` method.
2. Validate that weapon buttons are created for each weapon in the inventory.
3. Check that each button is associated with the correct weapon type.

## **Dependencies:**
- `InventoryComponent`, `EntityService`, `Entity`, `WeaponConfig`, and `WeaponType` classes are required for the proper functioning of the tests.
- Mockito is essential for mocking dependencies.

## **Visual Testing**

### **1: Basic UI Rendering Tests**
1. Upon launching the game, verify the hotbar visually renders all equipped weapons correctly in the UI.
2. Ensure weapon buttons display appropriate weapon images and names.
3. Check that the table layout and spacing between buttons are appropriate, without overlapping or misalignment.
4. Validate that the colour indication (grey for non-equipped and white for equipped) for weapon buttons matches the actual equipped status of the weapon.

_Example: Inventory UI showing weapon buttons_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/d39cb39b-1b7e-4450-a8fc-078774ab88c8)

### **2: Interaction and Updates**
1. Interact with the weapon buttons to change the equipped weapon.
2. Ensure that the previously white button turns grey, and the selected button turns white.
3. Check if any tooltip or description (if applicable) displays the right information on hovering over a weapon button.
4. Equip different weapons in the game (outside of the `InventoryDisplayComponent`), then validate that the UI updates correctly.

_Example: Interacting with a weapon button_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/b5dc780d-f3fc-492b-adec-7f48ba9df19f)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/2cdeb509-7240-4d75-b911-310e3ce6a02b)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/b34148b2-06a3-4e82-9d00-e6329ed5040d)
