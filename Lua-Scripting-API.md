# Lua Scripting API

The game is made up of actors, which are collections of components such as `Transform`, `Rigidbody`, etc.
The scripting engine lets you create, modify, and destroy actors though lua scripts.

### Example scene
The point of entry to lua code is a scene. A scene is a table with callback functions such as `start` and `update(deltaTime)`. Here's an example:

```lua
local scene = {}

function scene.start()

    Game.makeActor {
        Name = "Camera",
        Transform = {
            position = { 0, 20, 0 },
            rotation = { 90, 0, 0 }
        },
        Camera = {}
    }

    Game.makeActor {
        Name = "Cube",
        Transform = {},
        RenderInfo = {
            mesh = "models/cube_flat.obj",
            material = {
                shininess = 10
            }
        }
    }
end

function scene.update(dt) 
    Game.findByName("Cube"):getComponent("Transform"):move(0, 0, 10 * dt)
end

return scene
```

This scene creates a camera and a cube that's moving forwards 10 units per second