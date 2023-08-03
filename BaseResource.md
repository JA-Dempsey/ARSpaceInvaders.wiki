# Description
A non-MonoBehavior class called by the Player script to track a resource. The resource and its name, along with the min and max for the resource are defined at creation of the BaseResource within Player.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _current | int | The current value of the resource |
| _max | int | The max value of the resource |
| _min | int | the min value of the resource |
| _critical | int | The critical value of the resource. A threshold that will switch the IsCritical bool flag that can be used for extra effects such as low-health |
| _isZero | bool | Boolean flag that is true only when the resource is at 0 |
| _isCritical | bool | Boolean flag that is true only when current resource value is below the defined critical level |

### Public
| Property | Type | Description |
|---|---|---|
| Current | public | int | Getter/setter for the _current property. Attempts to reduce below 0 will result in a 0 |
| Max | public | int | Getter/setter for the _max property. Cannot be negative. Negative numbers are changed to 0|
| Min | public | int | Getter/setter for the _min property. Cannot be negative. Negative numbers are changed to 0|
| Critical | public | int | Getter/setter for the _critical property. Cannot be negative. Negative numbers are changed to 0 |
| IsZero | public | bool | Getter/setter for _isZero flag |
| IsCritical | public | bool | Getter/setter for _isCritical flag |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| CheckFlags | public | void | Checks and sets all the flags for the resource. Forces checking the flags. |
| Decrease | public | void | Decreases the current value of the resource. Can be called by Player via the name BaseResource, or via its own methods. |
| Increase | public | void | Increases the current value of the resource. Can be called by Player via the named BaseResource, or via its own methods. |
