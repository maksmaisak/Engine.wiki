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
    Game.find("Cube"):getComponent("Transform"):move(0, 0, 10 * dt)
end

return scene
```

This scene creates a camera and a cube that's moving forwards 10 units per second

## `Game`
`Game` is a global table with the following functions:

### `Game.find(name)`
Gets an actor with the given name. Returns nil if none is found.
```lua
local cube = Game.find("Cube")
local position = cube:getComponent("Transform").position
print(position.x, position.y, position.z)
```

### `Game.makeActor(components)`
Creates an actor from a given table where keys are typenames and values are component definitions.
"Component definition" is an umbrella term for "whatever this component type might need to initialize itself".
By default the engine expects a table and just adds the component and assigns properties out of that table, but some component types may have special handling, such as "Name"
```lua
Game.makeActor {
    Name = "Camera",
    Transform = {
        position = { 0, 20, 0 },
        rotation = { 90, 0, 0 }
    },
    Camera = {}
}
```

### `Game.makeActors(actorDefinitions)`
Takes a list of actor definitions and runs Game.makeActor on all of them.

```lua
local scenery = {
    {
        Name = "Plane",
        Transform = {
            position = { 0, -1, 0 },
            scale    = { 10, 10, 10 }
        },
        RenderInfo = {
            mesh = "models/plane.obj",
            material = {
                shininess = 10
            }
        }
    },
    {
        Name = "DirectionalLight",
        Light = {
            intensity = 0.1,
            color = {0, 0, 1},
            colorAmbient = {1, 1, 1},
            kind = "DIRECTIONAL"
        },
        Transform = {
            rotation = {-20, 0, 0},
        }
    }
}

Game.makeActors(scenery)
```

### `Game.getTime()`

Returns the time in seconds since engine startup.
```lua
-- Make the cube move in a circle
local time = Game.getTime()
Game.find("Cube"):getComponent("Transform").position = {math.cos(time), 0, math.sin(time)}
```