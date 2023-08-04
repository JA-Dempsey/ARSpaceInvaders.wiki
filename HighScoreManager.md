# Description
A manager that saves and updates high scores after the game has ended.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| highScores | HighScores | A list of HighScores that contains a ScoreEntry list |
| TOTAL_TRACKED_SCORES | const int | Constant for how many scores to track |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| AddScore (ScoreEntry score) | public | void | Add a score to the highScores and sort it. Any items > TOTAL_TRACKED_SCORES are dropped |
| LowestScore | public | int | Returns the lowest score in highScores |
| SaveScore | public | int | Saves score into PlayerPrefs (saving data) |
| AtCapacity | public | bool | Returns a bool if the current highScores count is greater than the total allowed |