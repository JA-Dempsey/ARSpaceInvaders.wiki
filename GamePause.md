# Description
Allows switching of the scene to the main menu to pause the game.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| touchStartPosition | Vector2 | The start position of a touch. Should be a Touch.position after an Input.GetTouch(i) |
| swipeThreshold | float | The threshold for a valid swipe, used after finishing a swipe to ensure accidental swipes don't occur |

### Public
| Property | Type | Description |
|---|---|---|
| ConfirmationScreen | GameObject | A reference to the GameObject ConfirmationScreen given to the script |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| ShowConfirmationScreen | public | void | Activates the confirmation screen given by the ConfirmationScreen GameObject. |
| ReturnToMainMenu | public | void | Loads the MainMenu scene |
| ReturnToGame | public | void | Calls the HideConfirmationScreen method |
| HideConfirmationScreen | public | void | Function that hides the confirmation screen given by the ConfirmationScreen GameObject |
