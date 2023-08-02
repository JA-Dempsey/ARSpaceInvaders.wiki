# Description

## Properties
### Private
| Property | Type | Description |
|---|---|---|


### Public
| Property | Type | Description |
|---|---|---|
| DestroyTrigger | bool | A bool flag that allows instant destruction of the object. The script will call DestroyObject when this DestroyTrigger is true |
| Explosion | GameObject | The explosion object that is instantiated at the gameObject when health falls to 0 |
| ExplosionScale| float | The damage to be done to health to make it destructible |
| Health | float | The health of a given destructible this script is attached to |

### Methods
| Name | Return Type | Description |
|---|---|---|
| DestroyObject | private void | Will instantiate an Explosion gameObject and destroy the object this script is attached to. }

### Collisions
| Name | Type | Description |
|---|---|---|
| OnCollisionEnter | Collision | When the object attached to this script touches a PlayerProjectile, the health is reduced and the object is destroyed. |

