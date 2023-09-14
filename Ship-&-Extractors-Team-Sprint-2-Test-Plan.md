# Extractor Animations
We plan to use mock testing to ensure that the expected animations function as intended, when intended.

# Extractor Resource Bar
The new changes to the extractor resource bar are very minor. These involve rounding the width of the bar to be pixel perfect, and updating the width of the extractor bar. There is no in-engine functionality that references these values, and any testing would be heavily dependent on the internal state of the classes or require a way to analyze the user input "visually". As such, these are left to user testing, as it is very clear if they ever stop working to a user.