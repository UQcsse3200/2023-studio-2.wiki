The access and update of the global game state `GameState` is facilitated through the `GameStateObserver`. The observer acts as the only point of external interaction to modify the game state data.  

Modification is obtained through `Event` triggers with the `GameStateObserver` acting as a Service Event Listener.  

The three key components of the Observer are determining modification behaviour, calling triggers, and getting state data.  
 