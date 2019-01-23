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
    Game.find("Cube"):getComponent("Transform"):move(0, 0, 10 * dt)
end

return scene
```

This scene creates a camera and a cube that's moving forwards 10 units per second

# General

## `Game`
`Game` is a global table with the following functions:

#### `Game.find(name)`
Searches for an actor with the given name. If found, returns an object that refers to that actor, otherwise returns nil.
```lua
local cube = Game.find("Cube")
local position = cube:getComponent("Transform").position
print(position.x, position.y, position.z)
```

#### `Game.makeActor(components)`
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

#### `Game.makeActors(actorDefinitions)`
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

#### `Game.getTime()`

Returns the time in seconds since engine startup.
```lua
-- Make the cube move in a circle
local time = Game.getTime()
Game.find("Cube"):getComponent("Transform").position = {math.cos(time), 0, math.sin(time)}
```

## `Actor`

#### `Actor:get(componentTypeName)`
Gets a component by name, returns nil if not found.

#### `Actor:add(componentTypeName)`
Adds a component of type with the given name and returns it.

#### `Actor:remove(componentTypeName)`
Coming soon

#### `Actor:destroy()`
Destroys the actor and invalidates this object

Properties | Type | Notes
---|---|---
isValid | bool | true if this actor is valid (non-destroyed).
name | string | 

####

# Components

## `Name`
Nothing more than a string

## `Transform`

Properties | Type | Notes
---|---|---
position | vector3 table | local position
rotation | vector3 table | local rotation in euler angles
scale | vector3 table | local scale

#### `Transform:move(x, y, z)`
#### `Transform:rotate(angle, x, y, z)`
Rotates `angle` degrees around axis (x,y,z). Normalizes the axis internally.
#### `Transform:scale(x, y, z)`
Multiplies the current scale by the given values.

## `RenderInfo`
Properties | Type | Notes
---|---|---
mesh | string | path to the mesh, relative to the assets folder. Write-only.

A second property, `RenderInfo.material`, is currently only settable when creating the component out of a component definition. See `Game.makeActor`. Supported properties of `material`:

Properties | Type | Notes
---|---|---
diffuseColor | vector3 table |
diffuseMap | string | path to the diffuse map
specularColor | vector3 table |
specularMap | string | path to the specular map
shininess | number | shininess in ADS shading

## `Camera`
No properties or functions at the moment.

## `Light`
Properties | Type | Notes
---|---|---
color | vector3 table |
intensity | number | 
colorAmbient | string | ignores `intensity`
kind | string | "Point", "Directional" or "Spot". Currently only settable through a component definition (see `Game.makeActor`).

## `Rigidbody`
Properties | Type | Notes
---|---|---
isKinematic | bool |
useGravity | number | 
bounciness | number | should be between 0 and 1
radius | number | As collision detection is currently only supported between spheres 
velocity | vector3 table |