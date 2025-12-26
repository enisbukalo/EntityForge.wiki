# Components

Components are small structs in the `Components` namespace that store *data* for entities. Most behavior lives in **systems** that iterate over entities and read/write these components.

Include everything with:

```cpp
#include <Components.h>
```

---

## Overview

| Category | Components | Primary system(s) |
|----------|------------|-------------------|
| Core | `CTransform`, `CName` | Many systems / debugging |
| Rendering | `CRenderable`, `CMaterial`, `CTexture`, `CShader` | `SRenderer` |
| Physics | `CPhysicsBody2D`, `CCollider2D` | `S2DPhysics` |
| Input | `CInputController` | `SInput` |
| Audio | `CAudioSource`, `CAudioSettings`, `CAudioListener` *(legacy)* | `SAudio` |
| Camera | `CCamera` | `SCamera` (and `SRenderer` view building) |
| Particles | `CParticleEmitter` | `SParticle` (rendered via `SRenderer`) |
| Scripting | `CNativeScript` | `SScript` |

---

## Core

### CTransform

Stores position/velocity/scale/rotation in world units.

Typical usage:

```cpp
Entity e = world.createEntity();
world.components().add<Components::CTransform>(e);

auto* tr = world.components().get<Components::CTransform>(e);
tr->setPosition({5.0f, 3.0f});
tr->setRotation(0.25f); // radians
```

Fields:
- `position` (`Vec2`)
- `velocity` (`Vec2`)
- `scale` (`Vec2`)
- `rotation` (`float`)

### CName

Human-readable name for debugging/tools.

```cpp
world.components().add<Components::CName>(e, "Player");
```

---

## Rendering

### CRenderable

Declares *what* to draw and basic draw ordering.

Key ideas:
- `visualType` controls the primitive/representation.
- `zIndex` controls layering (higher draws later).
- Line parameters are used when `visualType == VisualType::Line`.

Sizing note (important):
- For `VisualType::Circle` / `VisualType::Rectangle`, the renderer will use your `CCollider2D` size (circle radius / box extents) when present.
- If no collider exists, the renderer uses a small default size.

```cpp
auto* r = world.components().add<Components::CRenderable>(e);
r->setVisualType(Components::VisualType::Circle);
r->setColor(Color::White);
r->setZIndex(10);
```

### CMaterial

Per-entity material values (tint/blend/opacity). Used by the renderer when drawing.

```cpp
auto* m = world.components().add<Components::CMaterial>(e);
m->setTint(Color::White);
m->setOpacity(1.0f);
```

### CTexture

Texture *reference* (path string). The renderer handles loading/caching.

```cpp
world.components().add<Components::CTexture>(e, "assets/textures/player.png");
```

### CShader

Shader *reference* (vertex/fragment paths). The renderer handles loading/caching.

```cpp
world.components().add<Components::CShader>(e, "assets/shaders/water.vert", "assets/shaders/water.frag");
```

---

## Physics

### CPhysicsBody2D

Physics body configuration consumed by `S2DPhysics`.

Notes:
- This is configuration/data; Box2D runtime objects are owned by the physics system.
- Body type is `Static`, `Kinematic`, or `Dynamic`.

```cpp
auto* body = world.components().add<Components::CPhysicsBody2D>(e);
body->setBodyType(Components::BodyType::Dynamic);
body->fixedRotation = true;
```

Important fields:
- `density`, `friction`, `restitution`
- `fixedRotation`, `linearDamping`, `angularDamping`, `gravityScale`

### CCollider2D

Collider authoring data (supports multiple fixtures).

Common patterns:

```cpp
auto* col = world.components().add<Components::CCollider2D>(e);
col->createCircle(0.5f);          // radius (meters)
col->setRestitution(0.2f);
```

```cpp
col->createBox(0.5f, 0.25f);      // half extents (meters)
```

```cpp
col->createPolygon({{0,0}, {1,0}, {0,1}});
```

Features:
- Multiple fixtures: `fixtures` can contain multiple shapes
- Sensor support: `setIsSensor(true)` makes a trigger

---

## Input

### CInputController

Per-entity input “wiring” and action state.

Important: this is a **data-only** component.
- Desired bindings are stored in `bindings`.
- The latest action states are stored in `actionStates` (filled by `SInput`).

```cpp
auto* input = world.components().add<Components::CInputController>(e);

// In your script/system:
if (input->isActionActive("Jump"))
{
    // ...
}
```

---

## Audio

### CAudioSource

Request-driven audio playback on an entity.

```cpp
auto* src = world.components().add<Components::CAudioSource>(e);
src->clipId = "explosion";
src->volume = 1.0f;
src->playRequested = true;
```

Fields:
- `clipId` (sound identifier loaded in `SAudio`)
- `volume`, `loop`
- `playRequested`, `stopRequested`

### CAudioSettings

Persistent audio configuration intended for save/load.

```cpp
auto* settings = world.components().add<Components::CAudioSettings>(e);
settings->masterVolume = 0.8f;
settings->musicVolume  = 0.4f;
settings->sfxVolume    = 0.9f;
```

Fields:
- `masterVolume`, `musicVolume`, `sfxVolume`

### CAudioListener

Legacy listener volume configuration.

Notes:
- `SAudio` will prefer `CAudioSettings` if present, and only falls back to `CAudioListener` for backward compatibility.

```cpp
world.components().add<Components::CAudioListener>(e);
```

Fields:
- `masterVolume`
- `musicVolume`

---

## Camera

### CCamera

Camera configuration and runtime state (data-only, updated by `SCamera`).

Use cases:
- Set a camera as the active “Main” camera
- Follow an entity
- Clamp within world bounds

Key fields:
- `name`, `enabled`, `render`, `renderOrder`
- Follow: `followTarget`, `followEnabled`, `followOffset`
- View: `zoom`, `rotationRadians`, `worldHeight`, `position`
- Viewport: `viewport` (normalized 0–1)
- Clamp: `clampEnabled`, `clampRect`

Typical usage (follow a player + clamp to world bounds):

```cpp
// Assume player entity already exists
Entity player = /* ... */;

// Create a camera entity
Entity camEntity = world.createEntity();
auto* cam = world.components().add<Components::CCamera>(camEntity);

cam->name = "Main";
cam->enabled = true;
cam->render = true;

// View size in world units (meters)
cam->worldHeight = 12.0f;
cam->zoom = 1.0f;

// Follow setup
cam->followEnabled = true;
cam->followTarget = player;
cam->followOffset = Vec2(0.0f, 0.0f);

// Optional clamp (world-space bounds, meters)
cam->clampEnabled = true;
cam->clampRect.min = Vec2(-50.0f, -20.0f);
cam->clampRect.max = Vec2( 50.0f,  20.0f);

// Optional: set active camera by name via the camera system
// (requires access to SCamera, e.g. through SystemLocator)
// Systems::SystemLocator::camera().setActiveCamera("Main");
```

---

## Particles

### CParticleEmitter

Configures and stores particles for an emitter. Updated by `SParticle`.

Typical usage:

```cpp
auto* em = world.components().add<Components::CParticleEmitter>(e);
em->setActive(true);
em->setEmissionRate(50.0f);
em->setMinLifetime(0.5f);
em->setMaxLifetime(1.25f);
em->setStartColor(Color::White);
em->setEndColor(Color::Transparent);
```

Key capabilities:
- Emission shapes via `EmissionShape` (`Point`, `Circle`, `Rectangle`, `Line`, `Polygon`)
- Emission tuning (direction, spread, rate, burst)
- Lifetime/size/color/alpha over time
- Optional fade/shrink behavior

---

## Scripting

### CNativeScript

Attaches a user-defined C++ behaviour object to an entity.

- Implement `Components::INativeScript`
- Bind it via `CNativeScript::bind<T>(...)`
- The engine’s `SScript` system calls:
  - `onCreate(self, world)` once per instance
  - `onUpdate(deltaTime, self, world)` every frame

Minimal example:

```cpp
class Spinner final : public Components::INativeScript
{
public:
    void onUpdate(float dt, Entity self, World& world) override
    {
        auto* tr = world.components().tryGet<Components::CTransform>(self);
        if (!tr) return;
        tr->setRotation(tr->getRotation() + dt);
    }
};

auto* script = world.components().add<Components::CNativeScript>(e);
script->bind<Spinner>();
```

#### Save/load support for scripts

`CNativeScript` stores:
- `instance` (the script object)
- `scriptTypeName` (optional stable name)
- `created` (whether `onCreate` has run)

For load-time reconstruction, the save system uses `Serialization::ScriptTypeRegistry`:

```cpp
#include <ScriptTypeRegistry.h>

class PlayerController : public Components::INativeScript
{
public:
    static constexpr const char* kScriptName = "PlayerController";
    void onUpdate(float, Entity, World&) override {}
};

Serialization::ScriptTypeRegistry::instance().registerScript<PlayerController>(PlayerController::kScriptName);
```

To persist custom fields, implement `Components::ISerializableScript` and write/read fields via `Serialization::ScriptFieldWriter` / `Serialization::ScriptFieldReader`.

For full lifecycle details and execution model, see the scripting section in the API reference.

---

## Related Docs

- [Architecture](Architecture)
- [API Reference](API)
