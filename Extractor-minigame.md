# **Sprint 1-4**
## **Introduction**

In the game, the extractor minigame feature is designed as an immersive experience that allows players to repair extractor by clicking on it. The core of the extractor mini-game is a racing mini-game in which players must repair as quickly as possible to avoid affecting their schedule or causing more damage to the enemy during the repair.

Based on the new requirements, we added new elements to increase player engagement, such as the need to use the right tool for repairs that would otherwise result in punishment, to prevent players from doing things lightly。
 
## **Members**
Arsh Upadhyaya (@mr-popo123)
Zhen Feng (@Foref)
Junxian Huang(@JunxianHuang)


# **Player Guide**
Left Mouse click to control,just click to choose tool and then click on right entity to repair.
 
# **Code Documentations**
[ExtractorMinigameWindow.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/ExtractorMinigameWindow.java)

 [ExtractorMiniGameArea.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/areas/ExtractorMiniGameArea.java)

[ExtractorMiniGameScreen.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/screens/ExtractorMiniGameScreen.java)

partly in[StructureFactory.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/entities/factories/StructureFactory.java)

[ExtinguisherInputComponent.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/input/ExtinguisherInputComponent.java)

[FireInputComponent.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/input/FireInputComponent.java)

[HoleInputComponent.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/input/HoleInputComponent.java)

[SpannerInputComponent.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/input/SpannerInputComponent.java)

[ExtractorRepairPartComponent.java](https://github.com/UQcsse3200/2023-studio-2/blob/4a419f32f3c15b008141d348d5cc6cca439e193c/source/core/src/main/com/csse3200/game/components/ExtractorRepairPartComponent.java)

**Assets/Design Decisions:** 

extinguisher：A button icon that helps users select fire extinguishers

<img width="64" alt="extinguisher" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/54fab606-a767-46bc-a29f-f40d13e218d7">

extinguisherCursor:After the user mouse image is changed, the corresponding tool is extinguisher

![extinguisherCursor](https://github.com/UQcsse3200/2023-studio-2/assets/140684413/1b55d874-0026-4030-9bb4-19c1865e6950)

bang：Using the wrong tool to repair  will cause it to need to be repaired again!

![bang](https://github.com/UQcsse3200/2023-studio-2/assets/140684413/d5f12b07-280c-437b-aded-6ea7961f32dd)

fire：Machine damage is part of a description of the appearance of this icon，That means there's a fire and it needs to be put out

![fire](https://github.com/UQcsse3200/2023-studio-2/assets/140684413/6965a067-fb2a-489d-af42-d0c95122a821)

Hole：Machine damage is part of a description of the appearance of this icon，That means physical damage. It needs to be repaired by spanner

![Hole](https://github.com/UQcsse3200/2023-studio-2/assets/140684413/f68365df-95a9-42b4-8740-272ae9052215)

spanner:A button icon that helps users select spanner

<img width="64" alt="spanner" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/57c9d464-0110-4748-be74-e60e62103e92">

 spannerCursor:After the user mouse image is changed, the corresponding tool is spanner

<img width="64" alt="spannerCursor" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/fb191236-b8c9-40c7-9702-603d8064d1f2">

else due to incident trouble have not been pushed to the main in sprint 3

# **UML Diagram**
<img width="213" alt="ExtractorMiniGameArea" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/81d03b80-39c1-413d-8644-4a34c945e746">

<img width="203" alt="ExtractorMiniGameScreen" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/a4270473-ae83-4faf-af4e-58009f0c79a9">

<img width="208" alt="ExtractorRepairPartComponent" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/1712bf3b-ee96-4835-9084-4843f4c4f0bf">

<img width="212" alt="ExtractorMiniGameWindow" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/56c13d67-f839-4ee7-a1a4-a32038ae1e69">

<img width="695" alt="RelatedInput components" src="https://github.com/UQcsse3200/2023-studio-2/assets/140684413/22e8ed49-762e-4063-a42c-926859af87b0">

ps UML is the sprint 3 version while the code is not pushed due to some reason

## Junit test
[ExtractorWindowTest.java](source/core/src/test/com/csse3200/game/ExtractorWindowTest.java)

[ExtractorGameAreaTest.java](source/core/src/test/com/csse3200/game/areas/ExtractorGameAreaTest.java)

[ExtractorScreenTest.java](source/core/src/test/com/csse3200/game/screens/ExtractorScreenTest.java)

[ExtinguisherInputComponentTest.java](source/core/src/test/com/csse3200/game/input/ExtinguisherInputComponentTest.java)

[FireInputComponentTest.java](source/core/src/test/com/csse3200/game/input/FireInputComponentTest.java)

[HoleInputComponentTest.java](source/core/src/test/com/csse3200/game/input/HoleInputComponentTest.java)

[SpannerInputComponentTest.java](source/core/src/test/com/csse3200/game/input/SpannerInputComponentTest.java)
