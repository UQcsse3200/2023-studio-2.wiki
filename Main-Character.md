# ********Design Inspiration - Main Character********

Here is the initial inspiration for the main character's sprite. As the game's theme is Escape Earth, the player's skin was intended to appear like he is wearing a space helmet to ensure his survival. It was also decided that the character sprite would be in a 16-bit pixel art style, to ensure cohesion in game asset design.

<img width="550" alt="Screenshot 2023-08-18 at 2 17 36 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/3f922086-d736-4ac2-8486-0cf8350f49db">


## ****Main Character's Weapon Inspiration****

Player weapons consist of a short range attack, long range attack and homing projectile.

## ****Main Character 8 Directional Designs****

While an initial character design was created by hand, it quickly became clear that without the skill to animate each individual animation frame, the best method would be to find a free, open-source sprite online and edit it to our needs. Accordingly, the following sprite was found, ([avaliable on itch.io](https://gamekrazzy.itch.io/8-direction-top-down-character), created by Gamekrazzy). This sprite came will 8-directional movement animations, and dodge animations.

<img width="485" alt="Screenshot 2023-09-13 at 10 08 15 am" src="https://github.com/UQcsse3200/2023-studio-2/assets/109852290/7e5f575c-2783-434d-be9e-e71525a1a559">

However, because the initial design called for a blonde sprite, the hair color was changed. Additionally, to add a level of reality to the game, each frame of the sprite sheet was edited such that the sprite had an astronaut helmet on for levels that take place on other planets. This can be seen below:

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/cec0b428-16a0-4871-842b-ec12cebf974d)

Full sprite sheet: 

![image](https://github.com/UQcsse3200/2023-studio-2/assets/140381186/f0809b38-31b1-4d26-9e36-3d064519674b)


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
                    ServiceLocator.getResourceService().getAsset("images/player.atlas", TextureAtlas.class));
    animator.addAnimation("Character_StandDown", 0.2f);
    animator.addAnimation("Character_StandUp", 0.2f);
    animator.addAnimation("Character_StandLeft", 0.2f);
    animator.addAnimation("Character_StandRight", 0.2f);

    animator.addAnimation("Character_DownLeft", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_UpRight", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_Up", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_Left", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_DownRight", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_Down", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_UpLeft", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("Character_Right", 0.2f, Animation.PlayMode.LOOP);

    animator.addAnimation("Character_RollDown", 0.1f, Animation.PlayMode.NORMAL);
    animator.addAnimation("Character_RollRight", 0.1f, Animation.PlayMode.NORMAL);
    animator.addAnimation("Character_RollLeft", 0.1f, Animation.PlayMode.NORMAL);
    animator.addAnimation("Character_RollUp", 0.1f, Animation.PlayMode.NORMAL);
```

Here is the link of [Player Asset](https://github.com/UQcsse3200/2023-studio-2/wiki/Testing-of-Player-Assets) Testing. 