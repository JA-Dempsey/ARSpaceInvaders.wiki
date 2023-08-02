# Description
Manages how space debris and enemies are spawned.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| enemySpawnInitiated | bool | Flag that shows if enemy spawn has been initiated |
| delaySecondsBetweenWaves | int | Determines how long to wait between waves |

### Public
| Property | Type | Description |
|---|---|---|
| EnemySpawner | Spawner | Reference to a Spawner that spawns enemies |
| DebrisSpawner | Spawner | Reference to a Spawner that spawns debris |
| WaveTextDisplay | TMP_Text | The text for the current wave |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| EvaluateEnemies | private | void | Finds and evaluates how many objects tagged with "Enemy" and invokes the newWave method |
| newWave | private | void | Displays the UI text element, and Invokes the spawn method of the two spawners with a given delay |
| hideText | private | void | Hides the UI text for spawns |
