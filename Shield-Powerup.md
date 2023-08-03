# Description
Script that creates a PowerupEffect and applies it to the player when the attached object collides with Player. It made more sense to make individual scripts for each Powerup as they could each have different effects, requirements for time applied, etc. The shield powerup adds to the shield resource when the player collides with the powerup.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _powerupEffect | PowerupEffect | The effect for the powerup. Contains the scale of the powerup to apply via the Effect method. |
| _playerScript | Player | The script component "Player" from the Player GameObject. Used to update resource/vital values |
| _isImmediate | bool | Flag that determines if the powerup should be immediate or over time |

### Public
| Property | Type | Description |
|---|---|---|
| IsImmediate | bool | Getter/Setter for the _isImmediate bool flag |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| Effect | public | void | Applies the effect to the Player script of the Player Object. For ShieldPowerup, this adds Shield to the Player |

### Collisions
| Name | Type | Description
| OnTriggerEnter | Collider | Applies the effect and destroys the powerup when it collides with the "Player" tagged object |