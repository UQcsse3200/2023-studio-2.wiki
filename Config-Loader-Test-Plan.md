Due to reduced scope (3 team members not contributing anything this sprint) these tests had to be cut back. The test plan represents what is intended to be implemented in sprint 4, though the testup and teardown code has been implemented as a test already.

These tests are for the `ConfigLoader` class, which handles loading of game areas from config files. As the config loader has extremely high coverage, mock based testing is used to fake the underlying requirements. The ConfigLoader produces state, which is compared to expected state (handwritten) by assertion testing.

The config loader

# Setup
To test the config loader, the following static classes had to be mocked:
- LoadUtils
- FileLoader

Additionally, before each test, several variables needed to be set up to track:
- GameAreaConfig: An expected version was also created
- GameConfig: An expected version was also created
- AssetsConfig
- GameState
- PlayerConfig
- AreaEntityConfig

# Teardown
utilsMock and fileLoaderMock need to be closed as they are mocking static classes, to avoid leakage.

# Tests
- `loadNewValidGame()`
    - Attempts to load a non-existent game (therefore using the default game) successfully
- `loadSavedGame()`
    - Attempts to load a saved game successfully
- `loadInvalidGameFile()`
    - Attempts to load an invalid game file and throws the correct error
- `loadInvalidGamestateFile()`
    - Attempts to load an invalid game (due to an invalid gamestate) and throws the correct error
- `loadInvalidGameAssetsFile()`
    - Attempts to load an invalid game (due to an invalid assets file) and throws the correct error
- `loadNewLevel()`
    - Attempts to load a non-existent level (therefore using the default level) successfully. This test loads a mocked test level and not production levels.
- `loadSavedLevel()`
    - Attempts to load a saved level successfully.
- `loadInvalidSaveLevel()`
    - Attempts to load an invalid saved level and throws the correct error
- `loadNewMapDirectory()`
    - Attempts to load a non-existent map directory (therefore using the default) successfully.
- `loadInvalidSavedMapDirectory()`
    - Attempts to load an invalid map directory with the correct error.
- `LoadValidSaveMapDirectory()`
    - Attempts to load a valid saved map directory successfully.
- `LoadInvalidSaveMapDirectory()`
    - Attempts to load an invalid saved map directory with the correct error.
- `loadEntityFromFolder()`
    - Attempts to load an entity from a folder correctly
- `loadEntitiesFromFolder()`
    - Attempts to load multiple entities correctly
- `loadInvalidEntityFromFolder()`
    - Attempts to load an invalid entity from a folder with the correct error.
- `loadInvalidEntityPath()`
    - Attempts to load an invalid entity with an incorrect path, with the correct error.
- `loadValidConfigFile()`
    - Attempts to load a valid config file of arbitrary output class and ensure valid output.
- `loadInvalidConfigFile()`
    - Attempts to load a invalid config file of arbitrary output class and throw InvalidConfigException.
- `loadProductionGame()`
    - Attempts to load the production (not mocked) game fully, not performing assertion testing, but verifying there are no errors or invalid state. This will ensure that a failing production game cannot be committed to main.