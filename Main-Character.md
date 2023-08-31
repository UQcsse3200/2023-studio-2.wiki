# ********Design Inspiration - Main Character********

Here is the design Inspiration we have worked on. As the game's theme is Escape Earth thus the Player's skin looks like he is wearing red suit which has covered his whole body and carrying a backpack to gather essential resources for his journey. 


<img width="550" alt="Screenshot 2023-08-18 at 2 17 36 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/3f922086-d736-4ac2-8486-0cf8350f49db">


## ****Main Character's Weapon Inspiration****

<img width="314" alt="Screenshot 2023-08-25 at 1 32 17 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/aec1fe6b-8d8c-4156-a60d-982d486c77af">

<img width="285" alt="Screenshot 2023-08-25 at 1 33 47 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/f322665f-3369-4a48-9666-1562b8fc5884">

Weapon is a Baseball bat according to Sprint 1' Task Ticket

## ******Weapon's Movement Inspiration******

![pav-creations-lumberjack-melee-attack-animation](https://github.com/UQcsse3200/2023-studio-2/assets/85483796/dc1a6f69-7a44-40b3-9434-325c936027f8)

<img width="738" alt="Screenshot 2023-08-19 at 3 57 44 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/dd8e00ec-79e1-440f-aac6-3817661e12b6">

## ****Main Character 8 Directional Designs****

Following are the character's designs. With the support of design committee and Map team, player team come off with a 16x16pixel canvas design. 


<img width="228" alt="Screenshot 2023-08-25 at 1 46 23 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/ad84c931-6068-48ab-a0ce-b5f83607385e">
<img width="265" alt="Screenshot 2023-08-25 at 1 46 55 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/bd5d271b-ab69-4ca2-9767-0ff26deffe03">
<img width="179" alt="Screenshot 2023-08-25 at 1 47 12 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/259248f4-fd00-4910-90eb-599c273c1c77">
<img width="209" alt="Screenshot 2023-08-25 at 1 47 28 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/9d87dbd5-3a11-464d-b3f3-d9f0323d97f4">
<img width="228" alt="Screenshot 2023-08-25 at 1 47 41 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/ec5ff9cd-e48e-4924-a48c-a0cd232dad83">
<img width="210" alt="Screenshot 2023-08-25 at 1 47 56 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/c7034924-5a7a-4d68-a9bb-cd4525f5791d">
<img width="234" alt="Screenshot 2023-08-25 at 1 48 08 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/5d11b7be-26d4-410c-974f-bdaed2b5c198">
<img width="275" alt="Screenshot 2023-08-25 at 1 48 19 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/07b2042c-1e5b-4870-a4bd-b39e50bf7cca">

COLOUR PALETTE - 
1. Front(head) - #ffad60, #ffcd94, #ffdbac, #f1c37d, #787572, #947b62
2. Front(Above waist) - #613d24, #e00422, #f5234d, #ffad60, #f1c37d, #ed8c2b, #c68642, #8d5524, #613d24, #765339
3. Front(Waist) - #090300, #391e0b
4. Front(Below waist) - #e00422, #cc2929, #ed8c2b, #edb663, #f5234d

## ****Player Weapon (Baseball Bat)****

For this game, team has come up with the baseball bat as a weapon which will be functional throughout the sprints. dow below is the attachment of the weapon and also its movement.

<img width="361" alt="Screenshot 2023-08-25 at 2 57 21 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/d9db6e87-e3f5-4142-af60-4f391045909c">

## ****Implementation****


Player animations were created in PlayerFactory, based on playerSS.atlas. 
PlayerAnimationController class was then created to implement animations and create relevant events to be called upon in KeyboardPlayerInputComponent.

Animations added to PlayerFactory class are shown below:
```java
AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/playerSS.atlas", TextureAtlas.class));
    animator.addAnimation("UP", 1f);
    animator.addAnimation("DOWN", 1f);
    animator.addAnimation("LEFT", 1f);
    animator.addAnimation("RIGHT", 1f);
    animator.addAnimation("UP_RIGHT", 1f);
    animator.addAnimation("UP_LEFT", 1f);
    animator.addAnimation("DOWN_RIGHT", 1f);
    animator.addAnimation("DOWN_LEFT", 1f);
```

Here is the link of [Player Asset](https://github.com/UQcsse3200/2023-studio-2/wiki/Testing-of-Player-Assets) Testing. 