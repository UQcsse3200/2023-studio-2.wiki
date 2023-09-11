## Add a node to the Upgrade Tree

Upgrade Tree Nodes can be easily modified within the `UpgradeDisplay` class, and will be automatically drawn the Upgrade Window.

The path to modify tree nodes is: ```main -> components -> upgradetree -> UpgradeDisplay```


**Example: Adding multiple weapons to a rangedWeapons tree**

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
