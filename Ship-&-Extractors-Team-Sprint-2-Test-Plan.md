# Extractor Animations
We plan to use mock testing to ensure that the expected animations function as intended, when intended.

# Extractor Resource Bar
The new changes to the extractor resource bar are very minor. These involve rounding the width of the bar to be pixel perfect, and updating the width of the extractor bar. There is no in-engine functionality that references these values, and any testing would be heavily dependent on the internal state of the classes or require a way to analyze the user input "visually". As such, these are left to user testing, as it is very clear if they ever stop working to a user.

# Popup Component
This shares a lot of similarities to the extractor resource bar, however it does have actual functionality in the engine that can be tested. The visual elements are again difficult to test without heavy white box testing, however:
- The popup should move at a predictable rate and path, which should be verified.
- The popup should despawn at a specific time properly and be removed from the entities, which should be verified.

The first point can be checked using rather simple unit tests. Checking for the second point however is not possible due to how the engine is set up in testing, there is no way for a test to check if an entity has been removed. As such, this will need to be left to user testing.