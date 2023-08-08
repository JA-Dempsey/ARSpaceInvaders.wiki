Asset prefabs refer to prefabs that use assets to create some visual object in the game such as actual enemies, powerups, debris (excluding UI).

## Bunker/Shield
### Bunker
![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/4406706b-e5ef-41e6-872f-908ad67e282d)

The bunker, or shield, represents a shield that a player can create to protect themselves against projectiles from the enemies.

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/0dd8d89e-3400-4141-8a9a-719d7a6cd459)

| Name | Description |
| ---  | --- |
| Health | The number of hits the barrier can take |
| Explosion | The explosion prefab/asset/game object to use when shield destroyed |
| Explosion_scale | Scale of the explosion (size) |
| Destroy Trigger | Forces destruction of shield. For testing |
| Audio Data | Sound for the prefab |

### BunkerExplosion
Contains the Particle System and Sound information for an explosion. Changing options here would change the look and sounds of things.

## Enemy

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/061e6c43-a108-4bc9-ab9f-fcb2d532eb45)
#### HealthDestructible
| Name | Description |
| ---  | --- |
| Health | Health for the projectile |
| Explosion | Asset to use when projectile destroyed as explosion |
| Explosion_scale | Size of explosion |
| Destroy Trigger | Force destruction of projectile |
| Enable Fade | Enables fade for the explosion |
| Audio Data | Audio for the explosion |

#### Look At
Simple script that will force the game object to look at the Selected Target Object (Player)

---

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/2c3abe78-065f-4a7f-bd57-9f2a79a0da26)

#### Spawn Projectile
| Name | Description |
| ---  | --- |
| Delay | Delay before shooting |
| Projectile Prefab | Projectile to fire |
| Over Write Speed | Use given speed rather than default |
| Projectile Speed | The speed to use for projectile |

#### Random Model
An array of prefabs for enemies to spawn. Also prefabs.

---

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/b693fd09-8e4b-4cb5-b10c-f126d347a1d0)

#### Closing Speed
| Name | Description |
| ---  | --- |
| Target | Target to close in on |
| Velocity | Speed of movement toward target |
| Sideways Velocity | Side to side movement velocity |
| Cross Velocity | Velocity for cross movements |
| Distance | Length of distance vector |

#### Target
The targeting system for enemies.
| Name | Description |
| ---  | --- |
| Target Color | Color for the indicators |
| Need Box Indicator | Whether to use box indicator around enemy |
| Need Arrow Indicator | Whether to use arrow indicator pointing to enemy |
| Need Distance Text | Text showing distance to enemy |

## Debris (Asteroids and Satellite)

The following contain the important components for debris. The difference between the different asteroids and the satellite are the assets used to render the different prefabs.

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/3348de83-975d-4171-b7c2-6211f5c8bab7)

#### Health Destructible - See [Enemy - Health Destructible](https://github.com/JA-Dempsey/ARSpaceInvaders/wiki/Asset-Prefabs#healthdestructible)

#### Bounded Motion
| Name | Description |
| ---  | --- |
| Velocity | Velocity for movement of object |
| Current Velocity | Initial velocity for the object |

#### Random Angular Velocity
| Name | Description |
| ---  | --- |
| Upper Bound | Maximum for angular velocity |
| Lower Bound | Minimum for angular velocity |
| Rotation Vector | Rotation imparted to object |

## Powerups

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/47327277-11e5-4fd9-82ab-e46392e56f3d)

| Name | Description |
| ---  | --- |
| Powerup Scale | How much of an effect the powerup has on the player |

Below some graphics for the powerups are provided.

### Energy Powerup
![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/f272f07b-6869-47ae-8271-c07523096461)

### Health Powerup
![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/0fc864fc-90a7-4547-867c-9334cf27d566)

### Shield Powerup
![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/8e175512-9b92-4df8-816e-1f27a4891373)


## Projectiles ( Red and Blue Laser)
The Red Laser and Blue Laser prefabs are similar, with different options depending on what's needed.

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/d2773d03-e47b-415e-a633-9ba3935914bf)

From the Volumetric Line Asset, see its documentation - See [Laser Projectiles - Volumetric Lines](https://assetstore.unity.com/packages/tools/particles-effects/volumetric-lines-29160)

![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/b5e428d7-c46b-413f-b351-8d6874e66086)

| Name | Description |
| ---  | --- |
| Speed | The speed of the projectile |


![image](https://github.com/JA-Dempsey/ARSpaceInvaders/assets/63936305/8c66bf4a-684c-44e8-afe3-d6e06a61b05f)

#### Audio Source
Used internally in Shoot Audio, leave empty without clip or output.

#### Shoot Audio
| Name | Description |
| ---  | --- |
| Audio | The Audio Sources |
| Laser clips | The possible sounds to play when shooting. Randomly selected between all options provided |



