# Description
When this script is attached to an object, it allows for randomized motion that will reflect off any boundary objects given a Boundary tag.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| currentVelocity | private Vector3 | The current velocity of the GameObject this script is attached to |
| rb | private Rigidbody | The Rigidbody from the GameObject this script is attached to |


### Public
| Property | Type | Description |
|---|---|---|
| Velocity | public float | Indicates the velocity to impart to rigidbody |


## Collisions
| Method | Type | Description |
|---|---|---|
| OnCollisionEnter | Collision | Reflects the GameObject when it collides with a boundary within the game |

