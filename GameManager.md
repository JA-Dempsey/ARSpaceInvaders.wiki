# Description
Global instance manager that manages the state of the game and switches between scenes.

## Properties

### Enum
| Enum | Description | Enum List |
| --- | --- | --- |
| GameState | Binds numbers as a specific state the game is in given as follows: |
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
| State | GameState | 
### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
