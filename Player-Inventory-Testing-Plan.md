# Introduction:
The Player Inventory adds further levels of depth to the game by allowing the player to hold melee, ranged, and buildables in an easily accessible manner - with keyboard buttons `1`, `2`, and `3` to equip each, respectively. Building from Sprint 2, an `UpgradeDisplayComponent` was created to cater to UX design principles such as ease of use. 

The `InventoryComponent` and `InventoryDisplayComponent` were tested in accordance with the following testing plans:

# Test Plan for InventoryComponent

## Objective:

To validate the correct behaviour of the inventory after pressing down number keys (1/2/3) and the tab in the `InventroyComponent` class by ensuring:
- The correct inventory slot is activated when the player switches weapons.
- The correct weapon types are obtained and updated according to the active inventory slots.

## Methodology:

### **beforeEach (BeforeEach):**
* Create sample `WeaponConfig` and `PlayerConfig` for testing purposes.
* Create an InventroyComponent named inventory.

### **Test Case 1: testGetEquipped**

**Objective:** To validate active weapon slot.
**Steps:**
1. Ensure that correct information is passed when asked for an active weapon slot

### **Test Case 2: testEquippedDefault**

**Objective:** To validate the default active weapon slot.
**Steps:**
1. Ensure that the correct slot is active by default

### **Test Case 3: testReplaceSlotWithWeapon**

**Objective:** To validate the default active weapon slot.
**Steps:**
1. Replace weapon in ranged slot
2. Ensure the correct weapon is returned

### **Test Case 4: testSetEquipped**

**Objective:** To validate activation of specific weapon slots.

**Steps:**
1. Simulate activation of different weapon slots using `setEquipped`.
2. Ensure that the correct slot has been activated.

### **Test Case 5: testGetEquippedType**

**Objective:** To validate the weapon type returned for the active weapons slot.

**Steps:**
1. Set the active slot to 3 using `setEquipped`.
2. Simulate getting the type of active weapon using `getEquippedType`.
3. Ensure that the correct weapon type has been returned.

### **Test Case 6: testChangeEquippedType**

**Objective:** To validate weapon type upon updating active weapon.

**Steps:**
1. Set the active slot to 3 using `setEquipped`.
2. Simulate changing the type of active weapon using `changeEquipped`.
3. Ensure that the correct weapon type has been returned.

### **Test Case 7: testChangeEquippedAmmo**

**Objective:** To validate that equipped ammo is changed correctly

**Steps:**
1. Simulate changing the ammo using `changeEquippedAmmo`.
2. Ensure that the correct ammo has been changed.

### **Test Case 8: testGetEquippedCooldown**

**Objective:** To validate that weapon cooldown

**Steps:**
1. Get initial cooldown.
2. Update cooldown to 5.
3. Ensure that 5 is returned when `getEquippedCooldown` is called
4. Reset cooldown to initial cooldown

# Test Plan for InventoryComponent.InventoryItem

## Objective:

To validate the correct behaviour of the inventory items in the `InventroyComponent.InventoryItem` class.

## Methodology:
### **setUp (Before):**
* Mock necessary components such as `playerConfig`
* Create sample `WeaponConfig` for testing purposes.
* Create an InventoryItem named inventoryItem using configs and default values to be tested.

### **Test Case 1: testGetItem**

**Objective:** To validate correct weapon type is returned

**Steps:**
1. Ensure MELEE_WRENCH weaponType is returned

### **Test Case 2: testChangeItem**

**Objective:** To validate that the weapon type is changed correctly

**Steps:**
1. Change weapon type to RANGED_SLINGSHOT
2. Ensure RANGED_SLINGSHOT weaponType is returned

### **Test Case 3: testGetAmmo**

**Objective:** To validate the amount of ammo returned

**Steps:**
1. Ensure 30 ammo is returned

### **Test Case 3: testChangeAmmo**

**Objective:** To validate ammo amount is changed correctly

**Steps:**
1. Increase ammo by 10
2. Ensure 40 ammo is returned
3. Decrease ammo by 15
4. Ensure 25 ammo is returned

### **Test Case 4: testSetMaxAmmo**

**Objective:** To validate that the max ammo is changed correctly

**Steps:**
1. Change max ammo to 40
2. Ensure 40 ammo is returned

### **Test Case 5: testGetMaxAmmo**

**Objective:** To validate that the max ammo is returned correctly

**Steps:**
1. Ensure 40 ammo is returned

### **Test Case 6: testSetAttackCooldown**

**Objective:** To validate attack cooldown is changed correctly

**Steps:**
1. Change attack cooldown to 5
2. Ensure 5 attack cooldown is returned

### **Test Case 7: testGetAttackCooldown**

**Objective:** To validate attack cooldown is returned correctly

**Steps:**
1. Ensure 0 attack cooldown is returned

### **Test Case 8: testDecCoolDown**

**Objective:** To validate attack cooldown is decreased correctly

**Steps:**
1. Change attack cooldown to 3
2. Decrease attack cooldown by 1
2. Ensure 2 attack cooldown is returned

# Test Plan for InventoryDisplayComponent

## **Objective:**
To validate the correct behaviour of the `InventoryDisplayComponent` class ensuring:
* Inventory UI components are rendered correctly.
* Weapon buttons in the inventory are associated with the correct weapon types.
* Weapons can be equipped, and the UI updates appropriately.
* Table creation and updates happen as expected when weapons are equipped.

## **Methodology:**

### **Setup (BeforeEach):**
* Mock necessary components such as `EntityService`, `Entity`, `InventoryComponent`, and other necessary components.
* Create sample `WeaponConfig` and `WeaponType` for testing purposes.

### **Test Case 1: testConstructorInitialization**
**Objective:** To verify the correct initialisation in the constructor.
  
**Steps:**
1. Create an instance of `InventoryDisplayComponent`.
2. Validate that the player's events are retrieved and listeners are attached.

### **Test Case 2: testEquipEvent**
**Objective:** To validate the equipping event and its effects on the UI.
  
**Steps:**
1. Trigger an equip event.
2. Validate that the table is cleared and re-populated with weapon buttons.
3. Check that the button colours update based on equipped weapons.

### **Test Case 3: testUpdateButtonTableColor**
**Objective:** Verify the button colours change based on the equipped weapon status.
  
**Steps:**
1. Create a weapon button.
2. Invoke `updateButtonTableColor` for an equipped weapon.
3. Validate that the button's colour is white.
4. Invoke `updateButtonTableColor` for a non-equipped weapon.
5. Validate that the button's colour is grey.

### **Test Case 4: testMakeTableFunctionality**
**Objective:** To verify that the table is correctly created and populated with weapon buttons.
  
**Steps:**
1. Invoke the `makeTable` method.
2. Validate that weapon buttons are created for each weapon in the inventory.
3. Check that each button is associated with the correct weapon type.

## **Dependencies:**
- `InventoryComponent`, `EntityService`, `Entity`, `WeaponConfig`, and `WeaponType` classes are required for the proper functioning of the tests.
- Mockito is essential for mocking dependencies.

## **Visual Testing**

### Sprint 3:

#### **1: Basic UI Rendering Tests**
1. Upon launching the game, verify the Hotbar visually renders all equipped weapons correctly in the UI.
2. Ensure weapon buttons display appropriate weapon images and names.
3. Check that the table layout and spacing between buttons are appropriate, without overlapping or misalignment.
4. Validate that the colour indication (grey for non-equipped and white for equipped) for weapon buttons matches the actual equipped status of the weapon.

_Example: Inventory UI showing weapon buttons_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/d39cb39b-1b7e-4450-a8fc-078774ab88c8)

#### **2: Interaction and Updates**
1. Interact (`MOUSE1`) with the weapon buttons to change the equipped weapon.
2. Ensure that the previously white button turns grey and the selected button turns white.
4. Equip different weapons using another method, such as keyboard inputs `1`, `2`, or `3`, then validate that the UI updates correctly.

_Example: Interacting with a weapon button_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/b5dc780d-f3fc-492b-adec-7f48ba9df19f)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/2cdeb509-7240-4d75-b911-310e3ce6a02b)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/b34148b2-06a3-4e82-9d00-e6329ed5040d)

### Sprint 4:

#### **3: Ensure the unlocked items hotbar draws on the screen correctly**
1. Load into the game, and ensure Test 1 passes.
2. Ensure and observe the unlocked items hotbar positioned centrally at the bottom of the screen displays the default `WRENCH` melee item.
3. Click on any other slot on the right-hand side of the screen; for example, the building hammer.
4. Observe the unlocked items hotbar is updated and correctly displays an extractor and heal tool.

_Step 2 visualised_
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/510cb239-f0e8-431e-b225-081240d6130d)


_Step 4 visualised_
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/acdfe68a-b557-4baa-b275-430b132294b4)


#### **4: Unlocked items hotbar updates with slot change**
1. Load into the game, select the building hammer by clicking it or pressing `H`, then choose and place an extractor on the green Nebulite fissure:


_Nebulite Fissure located to the right of spawn_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/93014fe5-f482-4098-8f4f-17c83beaaf78)

2. Open the upgrade tree by pressing `U`, and purchase a `Bluemerang` by clicking the cost button once you have 275 Nebulite from the placed extractor.

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/3f98397d-6103-48c7-ae63-7f3071d0d199)
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/11de1129-f66b-489e-86fe-a7178ce603b6)

3. Click the `Bluemerang` icon within the upgrade tree menu, and observe it equipped in both the side hotbar and the unlocked items hotbar at the bottom.
 
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/808ca97e-429a-41da-a2c1-dfad115a8a3f)

#### **5: Unlocked item switching:**

1. Ensure Test 4 has been completed. _OPTIONAL: Purchase more upgrades from the upgrade tree._
2. Click between unlocked items on the bottom hotbar, and observe the right hotbar change similarly.

_Step 2: Before clicking `Bluemerang` in the bottom hotbar_
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/2d0e9776-97d2-451d-a9ac-ca75cda42e60)

_Step 2: After clicking `Bluemerang` in the bottom hotbar_
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/f2e5167c-1728-4f67-b869-15873e93dce0)


3. Ensure the weapon is correctly equipped by firing with `MOUSE1`:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/5cdb5297-496b-482d-bcec-14e117491f03)
