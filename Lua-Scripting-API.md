# Lua Scripting API

The game world is a collection of actors. An actor is a collection of components such as `Transform`, `Rigidbody`, etc. The data stored in the components determines what happens in the game.
The scripting engine lets you create, modify, and destroy actors and their components through lua scripts.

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
    Game.find("Cube"):get("Transform"):move(0, 0, 10 * dt)
end

return scene
```

This scene creates a camera and a cube that's moving forwards 10 units per second

# Reference
A complete reference of all available functions is listed on the following pages:

- [Game](https://github.com/maksmaisak/Saxion_Y2Q2_Rendering/wiki/Game)
- [Actor](https://github.com/maksmaisak/Saxion_Y2Q2_Rendering/wiki/Actor)
- [Components](https://github.com/maksmaisak/Saxion_Y2Q2_Rendering/wiki/Components)