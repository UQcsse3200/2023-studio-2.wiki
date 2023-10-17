
# Introduction

Creating an immersive and enjoyable gaming experience hinges on various technical and design factors. Among the technical elements, addressing code smells, ensuring adequate test coverage, and prompt bug fixing are paramount. Ignoring these can lead to disruptions like game crashes, excessive loading times, or unresolved in-game glitches. This wiki page details key areas which were addressed by the Player team.

## Code Smells

By analysing our Studio's codebase on Sonarcloud, we noticed that we had many poor programming practices, which may make the code harder to maintain and extend over time. We addressed issues related to duplicated code, overly long methods, and many more issues that Sonarcloud identified.

[Pull #485: Minor Code smells addressed](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/c8db0853df123d5ec15a21834b417fe222774a5e):
- This commit addressed code smells in multiple classes created by various teams in the Studio.
- Although the purpose of this commit was primarily to address bug fixes, some code smells were inadvertently fixed during the process.

[Pull #504: Minor Code smells addressed](https://github.com/UQcsse3200/2023-studio-2/pull/504/commits/80f392008599660c56893ca4f3edf32ab859fbdc):
- This commit addressed code smells in multiple classes created by various teams in the Studio.

## Code Coverage

Testing is vital to ensure all components work as expected. Our team identified bugs first hand, and also identified and addressed them through the use of Sonarcloud. This was done to ensure the final product was polished, and we are providing the user the best possible experience with the code we've produced.

**[commit] (link)**
- description of commit
## Bug Fixes

To maintain code quality our team actively utilised Sonarcloud by linking it with an IntelliJ plugin; [SonarLint](https://plugins.jetbrains.com/plugin/7973-sonarlint), which allowed us to identify and address bugs and code smells more easily.
To enable the user to have a seamless experience with the end game, our team identified and addressed many bugs:

### **Sonarcloud bug fixes**

[Pull #485: Sonarcloud Bug fixes](https://github.com/UQcsse3200/2023-studio-2/pull/485/commits/c8db0853df123d5ec15a21834b417fe222774a5e):
- This commit addressed 20 Sonarcloud-identified bugs over 14 classes created by multiple teams within the Studio.
- One notable instance was when SonarCloud identified a recurring problem related to the frequent use of `new Random()` in our code. By repeatedly creating a new instance of `Random`, we inadvertently introduced potential bugs due to the nature of random number generation. Specifically, Random was used in such a way that random number-generated seeds could be deterministic - which goes against the goal of generating a random number.
- SonarCloud flagged other minor potential bugs which were addressed within the commit, such as no/poor type casting, switch statements with no exit, and null checks

### VisualVM

todo
