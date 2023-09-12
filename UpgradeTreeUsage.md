## Add a node to the Upgrade Tree

Upgrade Tree Nodes can be modified within the `UpgradeDisplay` class, and will be automatically reflected within the upgrade tree game window.
The path to modify tree nodes is: ```main -> components -> upgradetree -> UpgradeDisplay```


**Example: Adding multiple weapons to a rangedWeapons tree**

This can be done in the `buildTrees` function in `UpgradeDisplay`

_Note: Each frame of code corresponds to the first, second and third images located below_

**FRAME 1: Create a root and child node**
```java
// Create a tree containing ranged weapons
rangedRoot = new UpgradeNode(slingshotConfig, WeaponType.SLING_SHOT);
        
// Create and add a child node to the root of the tree
UpgradeNode wrenchNode = new UpgradeNode(rangedWrenchConfig, WeaponType.THROW_ELEC_WRENCH);
        rangedRoot.addChild(wrenchNode);

// Add the ranged weapon tree to the list of trees (currently melee, ranged, and building hammer trees exist)        
trees.add(rangedRoot);

```

**FRAME 2: Add a child to the root node**
```java
UpgradeNode elecWrench = new UpgradeNode(rangedWrenchConfig, WeaponType.THROW_ELEC_WRENCH);
rangedRoot.add(elecWrench);
```

**FRAME 3: Add two children to the elecWrench node**
```
elecWrench.add(new UpgradeNode(rangedWrenchConfig, WeaponType.THROW_ELEC_WRENCH););
elecWrench.add(new UpgradeNode(rangedWrenchConfig, WeaponType.THROW_ELEC_WRENCH););
```

![Tree](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/d18e2256-4582-4f7e-ba83-0bdb80ec9c9b)


## Future Implements
* Line colour changes between locked and unlocked nodes (e.g. green-green for unlocked, red-red for locked).
* Dynamic materials display - currently it only updates when an item is purchased, or the window is reopened.
* Update the window background to be more in line with the Game Design UI goals.
* Upgrade confirmation (e.g. "Would you like to upgrade... Yes/No confirmation"
* Add Ship/Extractor placement or upgrades to the building tree.