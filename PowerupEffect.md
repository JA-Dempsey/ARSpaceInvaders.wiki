# Description
A basic class to track the PowerupEffect of a powerup.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _name | string | Name of the powerup |
| _decay | float | Decay timer for the powerup |
| _scale | int | Amount of the effect applied to the player |
| _isExpire | bool | Flag to set if effect buff has expired |

### Public
| Property | Type | Description |
|---|---|---|
| Name | string | Getter/Setter for _name |
| Decay | float | Getter/Setter for _decay |
| Scale | int | Getter/Setter for _scale |
| IsExpired | bool | Getter/Setter for _isExpired |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| UpdateDecay(float elapsedTime) | public | void | Reduces the decay timer by the given elapsedTime |