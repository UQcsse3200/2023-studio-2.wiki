# Overview
This wiki provides documentation for the BotanistAnimationControllerTest class, which is used to test the functionality of the BotanistAnimationController component in the game. This test class ensures that the animation controller correctly triggers animations based on events.

# Table of Contents
[Introduction](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#introduction)

[Test Setup](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#test-setup)

[Test Cases](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#test-cases)

[Test Case 1: animateWander](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Classtest-case-1-animatewander)

[Test Case 2: animateIdle](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Classtest-case-2-animateidle)

[Test Case 3: setDirection](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#test-case-3-setdirection)

[Mock Entity Class](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#mock-entity-class)

[Conclusion](https://github.com/UQcsse3200/2023-studio-2/wiki/Test-Plan:-BotanistAnimationController-Class#conclusion)

# Introduction
The BotanistAnimationController is a component responsible for controlling the animation of a botanist NPC entity. It listens to relevant events and triggers animations accordingly. The purpose of this test class is to verify that the animation controller behaves as expected when handling events.

# Test Setup
Before running the test cases, we set up the necessary objects and initialize the BotanistAnimationController and a mock AnimationRenderComponent.

<img width="378" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/4c3a395c-3a07-4059-a6ee-1abe814303fe">

Here, we create a mock AnimationRenderComponent and associate it with the BotanistAnimationController. We then call the create() method to initialize the animation controller.

# Test Cases
## Test Case 1: animateWander
This test case verifies that the animateWander method correctly triggers the wander animation.

<img width="464" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/44cbc1b9-04bc-42d4-937e-45b1bbdfc787">

We use Mockito to verify that the startAnimation method of the mock AnimationRenderComponent is called with the expected animation key.

## Test Case 2: animateIdle
This test case ensures that the animateIdle method correctly triggers the idle animation.

<img width="418" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/fd2fa0b2-5a6b-45f9-8521-562f37bbaac8">

Similar to the previous test case, we verify that the startAnimation method is called with the correct animation key.

## Test Case 3: setDirection
This test case checks whether the setDirection method properly updates the animation direction.

<img width="440" alt="image" src="https://github.com/UQcsse3200/2023-studio-2/assets/104201585/592d50a0-561e-489f-818b-b7ff66f91fe4">

We set the direction to "left," trigger the wander animation, and verify that the correct animation key is used based on the updated direction.

# Mock Entity Class
To simulate the entity for testing purposes, we create a mock class EntityMock that extends Entity. This mock class allows us to return the mock AnimationRenderComponent when the getComponent method is called.

# Conclusion
The BotanistAnimationControllerTest class provides thorough testing of the BotanistAnimationController component. By using Mockito and a mock entity class, we ensure that the animation controller functions correctly, triggering the appropriate animations in response to events. This testing helps maintain the integrity of the game's NPC animation system.