# Description
A projectile attached to the GameObject of the projectile containing its meshes/colliders/rigidbody. Determins the forward movement of the projectile at spawn. The rotation and position should be set at Instantiation of the Prefab that contains this script.

## Properties
### Public
| Property | Type | Description |
|---|---|---|
| Speed | float | The set speed of the projectile after spawning. Can be set in the editor/prefab |

### Collisons
| Name | Type | Description |
|---|---|---|---|
| OnTriggerEnter | Collider | Collider that determines when the projectile is destroyed. Shots fired from enemy should be set Projectile while shots fired from Player should be PlayerProjectile. The projectiles will not destroy originating or "friendly" fire |