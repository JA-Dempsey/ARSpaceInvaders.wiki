# Description
A script that assigns a random angular velocity to the object it's attached to while limiting the max velocity.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| rb | Rigidbody | The Rigidbody the velocity will affect. Automatically gathered from the object the script is attached to |

### Public
| Property | Type | Description |
|---|---|---|
| UpperBound | float | The upper limit for the angular velocity |
| LowerBound | float | the lower limit for the angular velocity |
