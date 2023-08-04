# Description
Script attached to the Player option or prefab that tracks the player's resources and current status (such as being alive). It will also update the given TMP_Text for each of the resources (for UI updating).

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _isAlive | bool | Boolean flag. True if the player is alive, otherwise false |

### Public
| Property | Type | Description |
|---|---|---|
| MaxHealth | int | Maximum health passed to the BaseResource class |
| MinHealth | int | Minimum health passed to the BaseResource class |
| MaxShield | int | Maximum shield passed to the BaseResource class |
| MinShield | int | Minimum shield passed to the BaseResource class |
| MaxEnergy | int | Maximum energy passed to the BaseResource class |
| MinEnergy | int | Minimum energy passed to the BaseResource class |
| CriticalHealth | int | Threshold of health. Values of health below this is considered critical |
| CriticalShield | int | Threshold of Shield. Values of shield below this is considered critical |
| CriticalEnergy | int | Threshold of energy. Values of energy below this is considered critical |
| HealthText | TMP_Text | Used to update UI Health Text |
| EnergyText | TMP_Text | Used to Update UI Energy Text |
| ShieldText | TMP_Text | Used to Update UI Shield Text |
| EnemyDamage | int | Damage done when Player hit by enemy |
| Health | BaseResource | Reference to Health BaseResource class, used to access any BaseFeature features directly |
| Shield | BaseResource | Reference to Shield BaseResource class, used to access any BaseFeature features directly |
| Energy | BaseResource | Reference to Energy BaseResource class, used to access any BaseFeature features directly |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| CheckHealth | public | bool | Checks if player is alive using the Health.IsZero flag |
| UpdateText | public | void | Updates the HealthText, ShieldText, and EnergyText with current Health, Shield, and Energy values |
| DamageHealth (int damage) | public | void | Method used to reduce the health by the given damage, and maintain flags when resources hit 0. Will deduct from Shields before deducting Health |
| HealHealth (int heal) | public | void | Method used to increase health by the given int value |
| DamageShield (int damage) | public | void | Method used to reduce the shield current value by the given int damage. Will deduct Health if the damage is greater than the Shield |
| RechargeShield (int recharge) | public | void | Method used to increase shield by the given int value |
| DamageEnergy (int damage) | public | void | Method used to reduce the energy by the given int energy |
| RechargeEnergy (int recharge) | public | void | Method used to increase health by the given int value |

