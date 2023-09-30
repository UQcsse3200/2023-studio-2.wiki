## Overview
[Player Inventory](#159) is used to switch between weapons and get details on the equipped weapon.

## Switch Weapons
Weapons can be switched by either cycling through them using "TAB" or using number keys to directly switch to a weapon.

## Update Weapons
Active weapons can be updated through weapon upgrades in the skill tree.

## Key Components
InventoryComponent class:

* `cycleEquipped`: Cycles through inventory when called.
* `getEquippedType`: Returns the details of the equipped weapon.
* `changeEquipped`: Updates active weapon.
* `setEquipped`: Actives a specific inventory slot

KeyboardPlayerInputComponent class:

* `triggerInventoryEvent`: Updates player inventory based on user input; can cycle between weapons or equip a specific weapon.


PlayerActions class:

* `updateInventory`: Updates Inventory.

## Future Directions

* Implementation of HUD for inventory.

## Inventory Display UI
### Initial design inspiration

_Game: Counter Strike: Global Offensive_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/bb905051-7524-417b-a03c-e31c5c244f8f)

### Final Sprint 3 Design

_Note: updated as of 29/09/2023_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/66c5aa7f-8d1b-4343-a06c-56d540cb8749)

## Testing plan
Player Inventory and Player Inventory Display has been tested in accordance with the [Player Inventory Testing Plan](https://github.com/UQcsse3200/2023-studio-2/wiki/Player-Inventory-Testing-Plan)