## `Game.audio` is a global table with the following functions:

#### `Game.audio.makeSound(filepath)`
Loads a sound from a file at the given path and returns it. When this sound is garbage-collected by lua, it stops playing. To avoid that, keep a reference to it until you don't need it anymore, or use `Game.audio.getSound` instead. 

See documentation on Sound

---

#### `Game.audio.getSound(filepath)`
Similar to `makeSound`, but only loads the sound once and returns a reference to that single sound every time it's called. Sounds loaded using this won't get deallocated, as they are retained by the engine. Useful if you don't want to keep a reference to the sound yourself and want to avoid the sound being garbage-collected while playing.

NOTE: this returns a reference to the same sound every time it's called, so if you want to have multiple sounds from the same sound file playing at the same time, use Game.audio.makeSound instead.

---

#### `Game.audio.makeMusic(filepath)`
Opens a file to stream music from. Returns a reference to a Music object. Stops playing if the music object is garbage-collected. 

See documentation on Music

---

#### `Game.audio.getMusic(filepath)`
Similar to `makeMusic`, but only opens the file once and returns a reference to that single Music object every time the function is called. Music objects returned from this won't get garbage-collected, as they are retained by the engine. Useful if you don't want to keep a reference to the music object yourself and want to avoid it being garbage-collected while playing.

NOTE: this returns a reference to the same music object every time it's called, so if you want to have multiple music tracks from the same file playing at the same time, use Game.audio.makeMusic instead.

---

## `Sound`

Functions | Notes
---|---
play()  | Start or resume playing
pause() | Pause
stop()  | Stop and rewind to beginning

Properties | Type | Notes
---|---|---
volume | float | from 0 to 100 inclusive
pitch | float | speed multiplier, 1 by default
duration | float | in seconds, readonly. Unaffected by pitch
loop | bool | is the sound looping. False by default
playingOffset | float | the current position along the track in seconds. You can manually increase this to skip parts of the sound
status | string | "Playing", "Paused", or "Stopped" depending on the current status. Read-only

## `Music`

Similar to sound, but streams the music from the file instead of loading it all at once. Preferable for large files, like long music tracks.

Functions | Notes
---|---
play()  | Start or resume playing
pause() | Pause
stop()  | Stop and rewind to beginning

Properties | Type | Notes
---|---|---
volume | float | from 0 to 100 inclusive
pitch | float | speed multiplier, 1 by default
duration | float | in seconds, readonly. Unaffected by pitch
loop | bool | is it looping. False by default
playingOffset | float | the current position along the track in seconds. You can manually increase this to skip parts of the track
status | string | "Playing", "Paused", or "Stopped" depending on the current status. Read-only