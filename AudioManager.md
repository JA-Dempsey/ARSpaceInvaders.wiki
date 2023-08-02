# Description
Static script that manages audio. As the scenes change the script will play background music or stop playing it as necessary, as well as managing general audio resources.

## Properties
### Private
| Property | Type | Description |
|---|---|---|
| audioSource | AudioSource | The source of audio|

### Public
| Property | Type | Description |
|---|---|---|
| Instance | static | The global AudioManager instance to keep it available with all scenes |
| BackgroundMusic | AudioClip | The clip of the background music to play |

### Methods
| Name | Type | Return Type | Description |
|---|---|---|---|
| OnSceneLoaded | private | void | Plays or stops playing the background music when the proper scenes are loaded given a Scene and a LoadSceneMode |
| PlayBackgroundMusic | private | void | Method that plays the background music from the audio clip given |
| StopBackgroundMusic | private | void | Method that stop the background music playing |