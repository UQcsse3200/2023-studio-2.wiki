Overview
This page explains the methodology for the implementation of the pathfinding for npc entities in the game. The pathfinder uses the A * algorithm [read more here](https://www.baeldung.com/java-a-star-pathfinding) which generates the closest path to the target, which is then handled by a `ChaseTask` in the `PriorityTask`. This allows the entity to traverse through the closest path to the target whilst considering the obstacles place in the map area. 

Implementation
The `ChaseTask` before handled the enemies by drawing a vector line from the entity to the target entity and allowed the entity to travel in the direction of the Vector. With the implementation of the pathfinder the `ChaseTask now makes the entity move to a target grid coordinate instead. The target grid is parsed to the `PathFinder` which will then return a list of `GridPoint2`. The `ChaseTask` then identifies the next "best" grid given by the pathfinder which will be the target location for the entity. Then the `ChaseTask` uses the `movementTask` to move the entity over to the next "best" grid. This step gets repeated until the entity reaches the grid where the target entity is located.

An example will be look like this:
ChaseTask(**enemy**, **target**, priority, maxdistance, mindistance)
- enemy starting_grid = enemy's gridposition for this case let it be (0,0)
- enemy target_grid = target's gridpostion for this case let it be (2,2)

Pathfinder.findPath(starting_grid, target_grid)
- returns [(1, 1), (2, 2)] //pathfinder returns the diagonal route since it is the closest path

ChaseTask
- target grid (1, 1) //grabs the first element in the pathfinder list 
- moves the enemy to the target grid by starting a new movementTask to move over to grid (1, 1)
- then checks if the target entity moves
-- if it moves, it will find a new path by using the pathfinder and repeats the process
-- if it doesn't move, the pathfinder will generate the same next "best" tile which will be (2, 2) and updates the movementTask to move over to the next grid.

This process repeats until it reaches the same grid position as the target entity.

Possible bugs and limitations of the pathfinder:
- Colliding with obstable hitboxes when going over to the diagonal grid
-- issue description: This happens when an entity tries to move to the next "best" grid which is a diagonal grid. However if there is an obstacle next to that grid, the corners of the entity and the obstacles could possibly collide and keep the entity stuck since the hitboxes are rectangular.
-- possible solutions: Make entities traverse an extra grid outwards so it easily misses the obstacle hitbox, or make all entity hitboxes circular or curved to lower corner collisions

- Not updating the obstacle map
-- issue description: The "RED" tiles which are grid coordinates that cannot be traversed on, are not updated throughout the game which limits the pathfinding for enemies to only the "RED" tiles that were first established when starting the game. As the game goes on the enemies will struggle to find a path to the target when newly placed walls are in the way. 
-- possible solution: apply an update function to the pathfinder class which will update the list of "RED" grids when a new entity is placed on the map

Testing
The test plan for the `PathFinder` class is written [here](https://github.com/UQcsse3200/2023-studio-2/wiki/Pathfinding-Test-Plan)
 


