# Description
A manager that tracks and updates text of a score for the game based on enemies killed/destroyed.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| enemies | GameObject[] | An array of objects in the game with the "Enemy" tag |
| pointsPerenemy | int | The points allocated per enemy killed/destroy |
| lastEnemyCount | int | The last total count of enemies found |

### Public
| Property | Type | Description |
|---|---|---|
| Score | int | The current score |
| ScoreText | The current text for the score |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| AddScore | public | int | Method that adds a given int value to the current score |
| evaluateEnemies | private | void | Method that finds all objects tagged as an "Enemy", tracks the count of enemies, and adds to the score based on how many enemies were destroyed |
