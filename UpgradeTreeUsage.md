## Code specifics
### Related Classes
`UpgradeNode` : Contains the data which is specific to a single node. This includes its image path, weapon type, children nodes, position on screen, etc.

`UpgradeTree` : Contains information relating to the overall tree such as unlocking or getting unlocked weapons and material subtraction from the extractors placed on the map.

`UpgradeDisplay` : Handles everything relating to drawing the upgrade tree window like drawing sprites, spacing nodes, connecting lines, etc.

## How to add or remove nodes
Within the `UpgradeDisplay` class is the `buildTrees` function which can be easily modified to change the upgrade tree:
1. **Define a desired weapon config and root node(s):** _(weapon configs can be found in `config/weapons.json`)_
```java
WeaponConfig katanaConfig = weaponConfigs.GetWeaponConfig(WeaponType.KATANA);
UpgradeNode root = new UpgradeNode(katanaConfig, WeaponType.KATANA);
```

2. **Add any amount of children to the newly defined root node with the `addChild` function:**
```java 
root.addChild(new UpgradeNode(katanaConfig, WeaponType.KATANA));
root.addChild(new UpgradeNode(katanaConfig, WeaponType.KATANA));
```

3. **Add the root node to the list of `trees`:**
```java
trees.add(root);
```

4. **Observe the newly created tree in-game:**
_Note: you must `F` to interact with the upgrade bench near the ship_

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/a8bb38a1-b5ff-497b-90f3-dccc53e3f90f)


## Future Implements
* Line colour changes between locked and unlocked nodes (e.g. green-green for unlocked, red-red for locked).
* Dynamic materials display - currently it only updates when an item is purchased, or the window is reopened.
* Update the window background to be more in line with the Game Design UI goals.
* Upgrade confirmation (e.g. "Would you like to upgrade... Yes/No confirmation"
* Add Ship/Extractor placement or upgrades to the building tree.

## UML Diagram
![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/fe5b1dc4-b901-491d-8372-d51fe429e7b9)
