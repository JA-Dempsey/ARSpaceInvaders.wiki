# Description
Attached to an empty GameObject, the PowerupSpawner will spawn Powerups defined as prefabs to the array provided in the Editor. The spawn area is defined by the boundary GameObjects, a circle area with a radius the size of the boundary.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _radius | float | Radius for the spawn area |
| _timer | ActionTimer | Timer to control the respawn rate |

### Public
| Property | Type | Description |
|---|---|---|
| SpawnTimer | float | The float time value to pass to the ActionTimer for initialization |
| Prefabs | GameObject[] | An array of prefabs to be spawn. Will be randomly selected to spawn from this list |
| MaxX | GameObject | +X Boundary |
| MinX | GameObject | -X Boundary |
| MaxZ | GameObject | +Z Boundary |
| MinZ | GameObject | =Z Boundary |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| SpawnPowerup | public | void | Spawns a prefab from the Prefabs[] array at a random location in a circle area defined by the boundary |
| SetTimer (float time) | public | void | Sets and resets the current timer value given a float time |
