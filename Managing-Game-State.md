The GameState service is a Java class that represents the current state of a game and facilitates state transitions while ensuring thread safety. It also provides a mechanism for registering and notifying listeners when the state changes.

## Usage

### 1. Import the GameState 
Make sure to import the GameState class into your Java project using:

```java
import com.csse3200.game.services.GameState;
```

### 2. Initializing through the ServiceLocator:

The recommended way to initialize and access the GameState service is through the `ServiceLocator` class. The `ServiceLocator` acts as a global registry for core game services, if you are unfamiliar with the `ServiceLocator` please [read more here](https://github.com/UQcsse3200/2023-studio-2/wiki/Service-Locator)

**Initialization:**
After creating an instance of GameState, register it with the 
```java
GameState gameState = new GameState();
ServiceLocator.registerGameStateService(gameState);
```

**Accessing:**
When you need to access the GameState service, retrieve it from the ServiceLocator:
```java
GameState gameState = ServiceLocator.getGameStateService();
```
### 3. Setting State Data:

You can set the state data using the setStateData method. Provide a map containing the new state data to be set. This method triggers state change callbacks to notify registered listeners.

```java
Map<String, Object> newStateData = new HashMap<>();
newStateData.put("score", 100);
newStateData.put("planet", "Mars");
gameState.setStateData(newStateData);
```

### 4. Getting State Data:
To retrieve an immutable copy of the current state data, use the getStateData method.
```java
Map<String, Object> currentState = gameState.getStateData();
```
Note: The returned map is immutable to ensure thread safety.

### 5. Updating the Existing State:
To update the existing state in the GameState service, you should follow a sequence of steps that involve getting the current state, making a copy of it, applying updates to the copy, and then setting the modified state back into the GameState. Here's how to do it:

```java
// 1. get the current state
Map<String, Object> currentState = gameState.getStateData();

// 2. make a copy of the state
Map<String, Object> newState = new HashMap<>(currentState);

// 3. Apply Updates to the Copy:
int currentScore = (int) newState.get("score");
int updatedScore = currentScore + 10;
newState.put("score", updatedScore);

// 4. Set the updated state
gameState.setStateData(newState);
```

### 6. Registering State Change Listeners:
You can register listeners that will be notified when the state changes. Implement the StateChangeListener interface and override the onStateChange method with the desired behavior.

```java
GameState.StateChangeListener listener = newStateData -> {
    // Perform actions based on the new state data
    int newScore = (int) newStateData.get("score");
    int newLevel = (int) newStateData.get("level");
    // ...
};

gameState.registerStateChangeListener(listener);
```

### 7. Unregistering State Change Listeners:
If you no longer need to listen to state changes, you can unregister a listener using the unregisterStateChangeListener method.

```java
gameState.unregisterStateChangeListener(listener);
```