# **Introduction**

This page will provide you the information related to the sounds effects which has been implemented in the Game. Sounds effects such as for **_Player_**, **_Enemy_**, and many **_other entities_**.  

## **Player Sound**

The player has been implemented with some effects such as _**walk**_, _**dodge**_, _**low-health**_ and _**weapon upgrade**_ sound effects. These sound effects handle by `Sound Config` and `Sound Component` and the trigger by the `EventHandler`

### **Player Walk Sound**

Walking sound of the player is trigger when player starts walking and is implemented in `KeyboardPlayerInputComponent`. This is how sound is been triggered for Player's walk in the given code Snippet.  


<img width="508" alt="Screenshot 2023-10-01 at 6 18 51 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/df80c06c-577a-4676-a465-5f4da6dd1f61">.       


<img width="507" alt="Screenshot 2023-10-01 at 6 19 03 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/592c27a5-08bb-4b3e-8abb-ea44b0dbf527">. 

`footstep` in given above code snippet is way of mentioning the audio file which is been implemented in .json file and `playSound` is a way of calling _**Sound Component**_ which handles the audio files



### **Player Dodge Sound**

Dodging sound of the player is trigger when player press `SPACEBAR` to Dodge and is implemented in `KeyboardPlayerInputComponent`. This is how sound is been triggered for Player's Dodge in the given code Snippet.  

<img width="508" alt="Screenshot 2023-10-01 at 6 26 25 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/5968f158-b773-4404-bdb7-44819fe49d66">. 

`dodge` in given above code snippet is way of mentioning the audio file which is been implemented in .json file and `playSound` is a way of calling _**Sound Component**_ which handles the audio files.



### **UpgradeTree Button**

Upgrade Tree is a Button on `Planet` screen plays the sound when player press `mouse click` on it. This button when click will open the weapon upgrade window to upgrade weapons. This is how sound is been triggered for Upgrade Tree button selection in the given code Snippet.

<img width="522" alt="Screenshot 2023-10-03 at 16 16 53" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/6a144b17-c76d-4b23-b29f-25b2c3192721">.

`upgradeTree` in given above code snippet is way of mentioning the audio file which is been implemented in .json file and `playSound` is a way of calling _**Sound Component**_ which handles the audio files.


### **UpgradeTree close Button**

UpgradeTree close button is inside of UpgradeTree Button on `Planet` screen which plays the sound when player press `mouse click` on it. This button when click will close the weapon upgradeTree window. This is how sound is been triggered for Upgrade Tree button selection in the given code Snippet.
<img width="563" alt="Screenshot 2023-10-19 at 12 20 28" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/7fab271c-5f68-49dc-b03c-2251e3064ba7">.

The above method in the given code snippet has been implemented in `UpgradeTree` class which triggers the sound when called in `UpgradeDisplay` class. below code snippet defines the methods call.

<img width="484" alt="Screenshot 2023-10-19 at 12 19 37" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/7dad4240-6fa8-463c-822d-86cc1450f5f2">.

### **Player Weapon's functionality **

Weapon's functionality is to attack the surrounded enemies in the game. The sound effect enhance the functionality of each weapon, and makes the player's experience more interactive. There are different levels of sound effects placed for individual weapons.

<img width="535" alt="Screenshot 2023-10-19 at 12 31 04" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/ef0417a2-c29b-40be-b3b0-879eac9d71bc">.

The above code snippet describes the placement and working of sound effects. `start` in the code snippets define the sound placed for the `melee weapons`, it will only play once in every attack. and `mid`  in the code snippet define the sound placed for the `Ranged Weapons`, it will play in a loop of every attack.


### **Player Weapon Upgrade**

Weapon Upgrade sound of the player is trigger when player press `mouse click` to near by button of each weapon picture in `Upgrade tree` and is implemented in `Upgrade Tree`. This is how sound is been triggered for Player's weapon upgrade selection in the given code Snippet.


<img width="545" alt="Screenshot 2023-10-01 at 6 37 37 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/82a22cf5-51a0-4395-afaa-ab9107ff5371">. 

`upgradeWeapon` in given above code snippet is way of mentioning the audio file which is been implemented in .json file and `playSound` is a way of calling _**Sound Component**_ which handles the audio files.


## **Structure Place Sound**

Sound effect has been implemented for placing structure. This is how sound is been triggered for structure placement in the given code Snippet.

<img width="634" alt="Screenshot 2023-10-19 at 12 47 38" src="https://github.com/UQcsse3200/2023-studio-2/assets/85483796/8fb71472-c5c8-4cf7-84d6-6ce83efc6991">.

`structurePlace` in given above code snippet is way of mentioning the audio file which is been implemented in .json file and `playSound` is a way of calling _**Sound Component**_ which handles the audio files.


## **Testing Plan**


Player Sound effects such as Walking, Dodging and Weapon Upgrade has been tested in accordance with [Player Sound Effects Testing Plan](https://github.com/UQcsse3200/2023-studio-2/wiki/Player-Sound-Effects-Testing-Plan)

