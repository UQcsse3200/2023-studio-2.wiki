The Upgrade Tree is a fundamental part of the game that allows players to upgrade to improved weapons and hammers. 
This initially extends to upgrade weapons and a building hammer (to place or upgrade to stronger walls) but in the future could include things like extractor or powerup upgrades. 

Upgrade purchases can be made with extracted ship resource `Nebulite` and the cost increases with the depth of the tree.

# Design
## Sprint 2
**Initial concept design:**

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/f9324579-68d8-4a45-b122-40c2dcb000f6)

**Final Implementation** _(with some example nodes)_:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/bf7943ae-3aae-4cda-a761-ceb37823c5d5)

## Sprint 3
**Initial concept design**

![image](https://github.com/UQcsse3200/2023-studio-2/assets/94519823/a5668551-52b9-4d51-bb37-4eaebcf0af0e)

**Final Implementation**:

[Background texture source](https://paperhatlizard.itch.io/cryos-mini-gui)

# How to use it
* The upgrade tree can be visited nearby the ship, and requires an `F` to interact on the upgrade bench.
* On interaction, you will be introduced to the upgrade tree which allows you to purchase improved weapons or building utility.
* The tree contains a melee, ranged, and building hammer tree - all of which provide unique upgrades to the player.
* Cost increases the deeper into the tree you go, so you must save up your `Nebulite` by using the [ship extractors](https://github.com/UQcsse3200/2023-studio-2/wiki/Ship-and-Extractors).
* Switching your equipped weapons to others within the tree is simple - just click on the desired node and equip it to a respective melee or ranged weapon by pressing `1` or `2` on your keyboard.
* Upgrading your building hammer allows you to place additional structures - simply equip your hammer by pressing `3` and then choose a building to place with the `T` key.

# Upgrades
_Note: These are as of 22/09/2023_
1. Melee: `Katana -> Wrench / Bees`
2. Ranged: `Boomerang -> Slingshot -> Bazooka`
3. Building Hammer: `Wooden hammer -> Stone hammer -> Steel hammer`

# Code Specifics
Code usage can be visited at the [Upgrade Tree Usage Wiki page](UpgradeTreeUsage)

# Testing Plan
The detailed testing plan is located on the [Upgrade Tree Testing Plan wiki page](https://github.com/UQcsse3200/2023-studio-2/wiki/Upgrade-Tree-Testing-Plan)

# Changes to plan
## Drawing the Upgrade Tree
- During the early stages of design, the upgrade tree was created by manually positioning images within a `Group` on the screen, with a fixed window background containing the outline of each node. As it became very tedious to position nodes while creating, modifying, and removing nodes, a new data structure was implemented to automatically draw and space nodes on the upgrade tree window.
- A tree data structure was chosen as it can be drawn in an aesthetic manner, and progression for upgrades drawn in a tree is popular in existing game solutions, such as "Skill Trees".
- As detailed in [code specifics](UpgradeTreeUsage), three root nodes are defined by default (melee, ranged and buildables) but this can be easily extended by simply adding nodes to the root tree. Each root/node can have any amount of children added to it (within reason to the confines of the game window). Additionally, each node is spaced horizontally and vertically in a recursive function - so no more tedious editing of each and every node in the tree.
## Tree Access
- Initially, the Upgrade Tree was accessed through an Upgrade Bench on the map by interacting with the `F` key. However, to cater to UX design principles such as ease of use, this access was changed to a UI button which allows the player to upgrade weapons/buildables at any time. 