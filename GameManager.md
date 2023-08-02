# Description
Global instance manager that manages the state of the game and switches between scenes.

## Properties

### Enum
| Enum | Description |
| --- | --- | 
| GameState | Binds numbers as a specific state the game is in given as below |
>     GameStart = 0,
>     SpawnEnemies = 1,
>     GamePaused = 2,
>     GamePlay = 3,
>     LevelWon = 4,
>     GameWon = 5,
>     GameLost = 6,
>     GameQuit = 7

### Public
| Property | Type | Description |
|---|---|---|
| Instance | GameManager | Static Game manager instance so it can be kept between scenes |
| State | GameState | A GameState enum used to track the state of the game |
| OnGameStateUpdated | static event Action<GameState> | An event based on the GameState to determine when the game state has been updated |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| UpdateState | public | void | Updates the state to the given a GameState and alerts other scripts or objects that a GameState event has occurred |
| HandleGameStart | private | void | Method that handles the start of the game, including how objects are created/used at the beginning of the main game scene |
| HandleSpawnEnemies | private | void | Method that allows the handling of enemies, their spawns, and their stats |
| HandleGamePaused | private | void | Method that deactivates time based updates in order to pause the game |
| HandleGamePlay | private | void | Method that tracks and updates how the game plays beyond the individual GameObject scripts |
| HandleLevelWon | private | void | Method that saves a player score and handles a level won event |
| HandleGameWon | private | void | Method run when the game is won |
| HandleGameLost | private | void | Method that handles what occurs when a game is lost |
| HandleGameQuit | private | void | Method that allows the application to quit |
