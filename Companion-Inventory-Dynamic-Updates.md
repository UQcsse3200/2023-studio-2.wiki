## Introduction
The CompanionInventoryDisplay class plays a pivotal role in game interfaces by visually representing a companion's inventory of powerups. This wiki page explores the inner workings of the class, with a specific focus on how it handles user input and provides dynamic updates to the displayed inventory.

## User Input and Interaction
InputOverrideComponent
At the heart of the interactive experience is the InputOverrideComponent. This component ensures that the CompanionInventoryDisplay takes precedence in user input when activated. By registering this component, the display can seamlessly capture user interactions, preventing interference with standard input mechanisms during inventory management.

## Real-time Updates and Dynamic Displays
Powerup Display
The CompanionInventoryDisplay excels in visualizing powerups through the creation of interactive buttons. Each button corresponds to a specific powerup, enhancing the user interface and making it intuitive for players.

## Dynamic Count Updates
A key feature of the class is its ability to dynamically update the count of each powerup. This is achieved through the creation of count buttons associated with each powerup type. These buttons, in turn, register listeners that respond to changes in the companion's inventory, ensuring that the displayed counts reflect the real-time availability of powerups.

## Responsive Gameplay
The dynamic nature of the inventory display contributes to a responsive and engaging gameplay experience. As users interact with the game and consume or acquire powerups, the CompanionInventoryDisplay responds instantly, providing visual feedback on the current state of the companion's inventory.

# Exit Strategies and Cleanup
## Exit Button
To ensure a smooth user experience, the class incorporates an exit button. This button triggers the removal of the inventory display from the game stage when activated. The cleanup process includes unregistering the InputOverrideComponent, preventing any lingering impact on user input after the inventory display is closed.

## Dependencies and Resource Management
# External Dependencies
The CompanionInventoryDisplay relies on external dependencies, including the InputOverrideComponent and resources such as textures. Developers should be mindful of these dependencies when integrating the class into their game projects.

## Resource Loading
Textures used for powerup buttons and background elements are loaded dynamically. This flexibility allows for easy customization of the visual elements associated with the inventory display.

# Conclusion
The CompanionInventoryDisplay, with its sophisticated input handling and dynamic updates, enhances the overall gameplay experience by providing players with a visually appealing and responsive companion powerup inventory interface. Developers can leverage the class to create immersive games with interactive inventory management features.
<img width="1440" alt="Screenshot 2023-10-10 at 9 54 28 AM" src="https://github.com/UQcsse3200/2023-studio-2/assets/62831255/6c77794a-d13b-4c0c-aace-411cfdb63e66">


