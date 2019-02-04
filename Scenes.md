# Scenes

A lua-defined scene is a table of callback functions that get called by the engine at specific moments. A scene script must return such a table. Such scripts may be used to load a scene using the `Game.loadScene` function, which takes the path to the script file. The engine automatically loads the scene specified by `Config.startScene` on startup.

All callback functions are optional and will only be called if they're actually provided. A scene with just the `update` function but no `start` function is still valid.

Here's a bare-bones example scene:

```lua
local scene = {}

function scene.start()
    print('scene started')
end

function scene.update(dt) 
    print(dt..' seconds have passed since the last update')
end

return scene
```

And now the same thing, just more compactly:

```lua
return {
    start = function()
        print('scene started')
    end,
    update = function(dt) 
        print(dt..' seconds have passed since the last update')
    end
}
```
 
## Functions

Name|Note
---|---
`start()`|Called once when this scene is being loaded
`update(dt)`|Called every update. `dt` stands for "delta time" – the time in seconds since the last update
`onCollision(actorA, actorB)`|Called when two actors collide