# Description
Script that allows exit from the game after confirming exit. Allows a return to the game if swiped in error above the threshold.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| touchStartPosition | Vector2 | The start position for a touch, should be a Touch.position |
| swipeThreshold | float | The threshold for determining a valid/invalid swipe |

### Public
| Property | Type | Description |
|---|---|---|
| ConfirmationScreen | GameObject | The confirmation to display when a swipe surpasses the given threshold |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| ShowConfirmationScreen | public | void | Activates the confirmation screen given by the ConfirmationScreen GameObject. |
| ExitGame | public | void | Exits the application/quits the game |
| ReturnToMainMenu | public | void | Calls the HideConfirmationScreen function to hide the confirmation screen. |
| HideConfirmationScreen | public | void | Function that hides the confirmation screen given by the ConfirmationScreen GameObject |


