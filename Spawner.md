# Description
Spawns NumObjects of the given Prefabs at random positions inside the given boundaries. The boundaries are +/- of each coordinate, and dictated by GameObjects within the scene and passed to the GameObject this script is attached to.

## Properties
### Public
| Property | Type | Description |
|---|---|---|
| NumObjects | int | The number of objects to spawn. |
| MaxX | GameObject | The +X boundary maximum, a gameObject in a Scene |
| MaxY | GameObject | The +Y boundary maximum, a gameObject in a Scene |
| MaxZ | GameObject | The +Z boundary maximum, a gameObject in a Scene |
| MinX | GameObject | The -X boundary maximum, a gameObject in a Scene |
| MinY | GameObject | The -Y boundary maximum, a gameObject in a Scene |
| MinZ | GameObject | The -Z boundary maximum, a gameObject in a Scene |
| Prefabs | GameObject[] | The prefabs for the entities to be spawned. A random item from this list will be spawned. |
| AimTarget | GameObject | The target the entities spawned by this script will shoot at/move around |
| Trigger | bool | A bool that determines if an object/entity should be spawned |

### Methods
| Name | Return Type | Description |
|---|---|---|
| Spawn | void | Will spawn numObjects of the given Prefabs[] list with random X, Y, Z coordinates based on the Boundary definitions |
