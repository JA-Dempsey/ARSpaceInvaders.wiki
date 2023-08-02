# Description
A simple timer to measure a time frame for an action. Given the amount of time in seconds, it allows tracking time for an action. Can be reset to repeatedly countdown for continuous spawning or other action at the given interval.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| _current | float | The current time for the timer, starting at the given _timer time |
| _timer | float | The time for the timer in seconds. The timer will count down from this value |
|_allowCountdown | bool | Used to pause a countdown. When false, will disable the countdown, otherwise the countdown will resume |

### Public
| Property | Type | Description |
|---|---|---|
| Timer | float | Getter/Setter for the _timer property |
| AllowCountdown | bool | Getter/Setter for the _allowCountdown property |
| IsZero | bool | Getter/Setter for the _isZero property.

### Methods
| Name | Return Type | Description |
|---|---|---|
| Start | void | Allows the countdown timer to countdown. Must call, usually in the Start of a Unity MonoBehavior Script. Without this, the timer will ignore any Updates |
| Reset | void | Resets the time back to the _timer time, and clears any IsZero flags |
| Update | void | Given a float deltaTime, will deduct the deltaTime from the current time (_current). It will not deduct beyond 0 and will trigger the IsZero bool flag to true when it reaches 0 |