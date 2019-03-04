## `Game.audio` is a global table with the following functions:

#### `Game.audio.makeSound(filepath)`
Loads a sound from a file at the given path and returns it. When this sound is garbage-collected by lua, it stops playing. To avoid that, keep a reference to it until you don't need it anymore, or use `Game.audio.getSound` instead. 

See documentation on Sound

---

#### `Game.audio.getSound(filepath)`
Similar to `makeSound`, but only loads the sound once and returns a reference to that single sound every time it's called. Sounds loaded using this won't get deallocated, as they are retained by the engine. Useful if you don't want to keep a reference to the sound yourself and want to avoid the sound being garbage-collected while playing.

NOTE: this returns a reference to the same sound every time it's called, so if you want to have multiple sounds from the same sound file playing at the same time, use Game.audio.makeSound instead.

---