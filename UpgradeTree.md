The Upgrade Tree is a fundamental part of the game that allows players to upgrade to improved weapons and hammers. 
This initially extends to upgrade weapons and a building hammer (to place or upgrade to stronger walls) but in the future could include things like extractor or powerup upgrades. 

Upgrade purchases can be made with extracted ship resource `Nebulite` and the cost increases with the depth of the tree.

## Design
Initial concept design:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/f9324579-68d8-4a45-b122-40c2dcb000f6)

Final Sprint 2 Design (with some example nodes):

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/bf7943ae-3aae-4cda-a761-ceb37823c5d5)


_Note, code usage can be visited at the_ [UpgradeTree Usage Wiki page](UpgradeTreeUsage)

## Code specifics
### Related Classes
`UpgradeNode` : Contains the data which is specific to a single node. This includes its image path, weapon type, children nodes, position on screen, etc.

`UpgradeTree` : Contains information relating to the overall tree such as unlocking or getting unlocked weapons and material subtraction from the extractors placed on the map.

`UpgradeDisplay` : Handles everything relating to drawing the upgrade tree window like drawing sprites, spacing nodes, connecting lines, etc.

### How to add or remove nodes
Within the `UpgradeDisplay` class is the `buildTrees` function which can be easily modified to change the upgrade tree.

## Testing Plan
The detailed testing plan is located on the [UpgradeTree testing plan wiki page](https://github.com/UQcsse3200/2023-studio-2/wiki/Upgrade-Tree-Testing-Plan)