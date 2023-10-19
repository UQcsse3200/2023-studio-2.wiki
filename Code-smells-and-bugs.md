
# Introduction

Addressing code smells and prompt bug fixing are required in order to provide the user an immersive and seamless experience with our game. Ignoring these can lead to disruptions like game crashes, excessive loading times, or unresolved in-game glitches. This wiki page details key areas that were addressed by the Player team.

## Code Smells

By analysing our Studio's codebase on Sonarcloud, we noticed that we had many poor programming practices, which may make the code harder to maintain and extend over time. We addressed issues related to duplicated code, overly long methods, and many more issues that Sonarcloud identified:

[Pull #485: Minor Code smells addressed](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/c8db0853df123d5ec15a21834b417fe222774a5e):
- This commit addressed code smells in multiple classes created by various teams in the Studio.
- Although the purpose of this commit was primarily to address bug fixes, some code smells were inadvertently fixed during the process.

[Pull #485: Large number of code smells addressed](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/6b108b4bb9a1903202aca64872f994ad71c062a2):
- This commit used SonarLint add on in IntelliJ to identify and eliminate code smells in a wide variety of classes.


[Pull #485: Removed all code smells from game/components/player/.](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/48aff6e18b5eddf821f428d606799732c30408aa):
- This commit addressed all code smells within the player components.
- The intention of this commit was only to remove code smells

[Pull #485: Numerous more commits addressing the removal of code smells](https://github.com/UQcsse3200/2023-studio-2/pull/485/):
- The following commit addressed some of the code smells present in game/components/companion/. [Link to commit](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/0c05ad550799169ea6471816bb330dbc3881bb41)
- The following commit also addressed companion related code smells (including companion, companion weapons, companion configs and companion factories) [Link to commit](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/6218de07ed23a93b28f71f566ca80202f68b4444)
- This commit targeted unused variable declarations, unused import statements and commented out code, in various files [Link to commit](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/1e3925e4bea56bb2c85793e722abcf04753d3bfa)
- The following commit continued to target the previously mentioned issues to reduce the number of code smells [Link to commit](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/7c6fc696c12ddf0c0aac9c3458a5a92c3e1011de)

[Pull #504: Minor code smells addressed](https://github.com/UQcsse3200/2023-studio-2/pull/504/commits/80f392008599660c56893ca4f3edf32ab859fbdc):
- This commit addressed code smells in multiple classes created by various teams in the Studio.

[Pull #555: Large amount of code smells resolved](https://github.com/UQcsse3200/2023-studio-2/pull/555/commits/31cc98818fbd5a95a2fa401e184e433a3e8a0994):
- This commit addressed code smells in a wide variety of classes, and were identified using the in-built SonarLint software in Intellij

## Bug Fixes

To maintain code quality our team actively utilised Sonarcloud by linking it with an IntelliJ plugin; [SonarLint](https://plugins.jetbrains.com/plugin/7973-sonarlint), which allowed us to identify and address bugs and code smells more easily.
To enable the user to have a seamless experience with the end game, our team identified and addressed many bugs:

### **Sonarcloud bug fixes**

[Pull #485: Sonarcloud Bug fixes](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/c8db0853df123d5ec15a21834b417fe222774a5e):
- This commit addressed 20 Sonarcloud-identified bugs over 14 classes created by multiple teams within the Studio.
- One notable instance was when SonarCloud identified a recurring problem related to the frequent use of `new Random()` in our code. By repeatedly creating a new instance of `Random`, we inadvertently introduced potential bugs due to the nature of random number generation. Specifically, Random was used in such a way that random number-generated seeds could be deterministic - which goes against the goal of generating a random number.
- SonarCloud flagged other minor potential bugs which were addressed within the commit, such as no/poor type casting, switch statements with no exit, and null checks
