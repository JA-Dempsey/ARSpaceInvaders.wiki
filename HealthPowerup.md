# Description
Script that creates a PowerupEffect and applies it to the player when the attached object collides with Player. It made more sense to make individual scripts for each Powerup as they could each have different effects, requirements for time applied, etc.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _powerupEffect | PowerupEffect | The effect for the powerup. Contains the scale of the powerup to apply via the Effect method. |
| _playerScript | Player | The script component "Player" from the Player GameObject. Used to update resource/vital values |
| _isImmediate | bool | Flag that determines if the powerup should be immediate or over time |
| _isFinished | bool | Flag that determines if the powerup buff effect is finished applying |
| _buffed | bool | Flag that determines if the player has already been buffed, for temporary buffs |

### Public
| Property | Type | Description |
|---|---|---|
| IsImmediate | bool | Getter/Setter for the _isImmediate bool flag |
| IsFinished | bool | Getter/Setter for the _isFinished bool flag |
| Buffed | bool | Getter/Setter for the _buffed bool flag |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| CheckImmediate | public | void | If the PowerupEffect decay is 0, the powerup should be applied immediately. Sets IsImmediate to true |
| Effect | public | void | Applies the effect to the Player script of the Player Object. For HealHealth, this adds Health to the Player |
| Decay | public | void | Reduces time from the Decay timer and sets the IsFinished to true when the timer is 0 |

### Collisions
| Name | Type | Description
| OnTriggerEnter | Collider | Applies the effect and destroys the powerup when it collides with the "Player" tagged object |