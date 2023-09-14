# **Overview**

Player Health Display the player's health on the game screen. It shows the health as in HealthBar as well as in digital format. 

Here is the Following Code Snippets of Player's health 

## **Player's health bar setup**


<img width="581" alt="Screenshot 2023-09-14 at 11 59 10 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/0ff1599e-1d3a-44ad-b754-a31ffc1d5f02">

_**ProgressBar**_ is a built in function libGdx framework it helps in creating healthbar and set the the min and max values. 

## **Setting up the healthBar Coordinates**

<img width="616" alt="Screenshot 2023-09-14 at 12 02 59 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/0c448973-3c99-480a-9bc3-0c267d6a6ad9">

## **HealthBar Updates**

<img width="447" alt="Screenshot 2023-09-14 at 12 04 59 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/8608ec2f-e7bd-428a-b806-c7a39709092e">

The _**updatePlayerHealthUI**_ is a function used in updating the Player's HealthBAr whenever health increases or decreases.

## **Dispose**
<img width="198" alt="Screenshot 2023-09-14 at 12 10 37 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/984d0e66-86b6-47bd-b0de-2eaea68ecc88">

The _**dispose**_ function is extended from _**RenderComponent**_ Class. Here the _**HealthBar.remove**_ is removing the old healthBar display so to add the updated healthBar when the Player is been _attacked_ or picked up _healthpowerUp_ 

## **Testing Plan**

HealthBar has been testing in accordance with the [HealthBar Test Plan](https://github.com/UQcsse3200/2023-studio-2/wiki/Player's-Health-Testing)

## **UML Diagram**

The UML diagram has been designed in accordance with _**[PlayerStatsDisplay](https://github.com/UQcsse3200/2023-studio-2/wiki/UML-Diagram-for-Player-Stats)**_ Class. 
