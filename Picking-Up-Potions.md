# Introduction

Potions often provide various benefits to the player or game characters, such as healing, enhancing abilities, or granting temporary buffs.

# Item Pickup Component

The ItemPickupComponent is a crucial part of the game's code responsible for handling the pickup of items like potions. This component is associated with entities that represent items on the game map. When a player or character comes into contact with an item, such as a potion, this component triggers the pickup action.

# Constructor

The ItemPickupComponent class has a constructor that takes a parameter called targetLayer. This parameter specifies the collision layer that trigger the pickup when a collision occurs.

<img width="379" alt="Screenshot 2023-09-14 at 1 40 53 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/62831255/8bf27017-b022-442b-be38-20a3fcee00a2">


# create() Method

In the create() method of the ItemPickupComponent, we set up the event listener to handle collisions between the item and other entities:
<img width="628" alt="Screenshot 2023-09-14 at 1 41 39 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/62831255/9e837c88-7c3f-4d67-9cb5-67a613ead14a">

# pickUp(Fixture me, Fixture other) Method

The pickUp method is at the core of the pickup process:
<img width="967" alt="Screenshot 2023-09-14 at 1 42 49 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/62831255/d63fb48e-1e6b-4132-b277-c5da729b851c">

# PotionFactory

The PotionFactory class is responsible for creating potion entities in the game. When creating potions, it associates them with various components, including the ItemPickupComponent, to enable the pickup mechanic.
<img width="861" alt="Screenshot 2023-09-14 at 1 44 26 PM" src="https://github.com/UQcsse3200/2023-studio-2/assets/62831255/2e2bc79e-ae48-4922-ae56-0721ed04b5f8">

# Conclusion

The process of picking up potions is facilitated by the ItemPickupComponent, which is associated with entities representing potions. When a collision occurs between a companion entity and a potion entity, the ItemPickupComponent triggers the pickup action. This action effectively removes the potion from the game world and allows players or characters to benefit from its effects.

