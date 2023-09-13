The Upgrade Tree is a fundamental part of the game that allows players to upgrade to improved weapons and hammers. 
This initially extends to upgrade weapons and a building hammer (to place or upgrade to stronger walls) but in the future could include things like extractor or powerup upgrades. 

Upgrade purchases can be made with extracted ship resource `Nebulite` and the cost increases with the depth of the tree.

## Design
**Initial concept design:**

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/f9324579-68d8-4a45-b122-40c2dcb000f6)

**Final Sprint 2 Implementation** _(with some example nodes)_:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/bf7943ae-3aae-4cda-a761-ceb37823c5d5)


_Note, code usage can be visited at the_ [UpgradeTree Usage Wiki page](UpgradeTreeUsage)

## Code specifics
### Related Classes
`UpgradeNode` : Contains the data which is specific to a single node. This includes its image path, weapon type, children nodes, position on screen, etc.

`UpgradeTree` : Contains information relating to the overall tree such as unlocking or getting unlocked weapons and material subtraction from the extractors placed on the map.

`UpgradeDisplay` : Handles everything relating to drawing the upgrade tree window like drawing sprites, spacing nodes, connecting lines, etc.

### How to add or remove nodes
Within the `UpgradeDisplay` class is the `buildTrees` function which can be easily modified to change the upgrade tree:
1. Define a weapon config and root node(s):
```java
WeaponConfig katanaConfig = weaponConfigs.GetWeaponConfig(WeaponType.KATANA);
UpgradeNode root = new UpgradeNode(katanaConfig, WeaponType.KATANA);
```

2. Add any amount of children to the newly defined root node with the `addChild` function:
```java 
root.addChild(new UpgradeNode(katanaConfig, WeaponType.KATANA));
root.addChild(new UpgradeNode(katanaConfig, WeaponType.KATANA));
```

3. Add the root node to the list of `trees`:
```java
trees.add(root);
```

4. Observe the newly created tree in-game:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/a8bb38a1-b5ff-497b-90f3-dccc53e3f90f)


## Testing Plan
The detailed testing plan is located on the [UpgradeTree testing plan wiki page](https://github.com/UQcsse3200/2023-studio-2/wiki/Upgrade-Tree-Testing-Plan)