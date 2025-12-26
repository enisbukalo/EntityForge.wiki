# API Reference

This page documents the public API for the 2D Game Engine, including all components and systems.

---

## GameEngine

The main entry point for the engine.

```cpp
#include <GameEngine.h>

GameEngine engine(windowConfig, gravity, subStepCount, timeStep, pixelsPerMeter);
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `windowConfig` | `WindowConfig` | - | Window initialization settings |
| `gravity` | `Vec2` | `{0, -10}` | World gravity (Y-up, m/s²) |
| `subStepCount` | `uint8_t` | `6` | Physics sub-steps per update |
| `timeStep` | `float` | `1/60` | Requested physics timestep (currently ignored; engine enforces fixed 60 Hz) |
| `pixelsPerMeter` | `float` | `100` | Rendering scale |

### System Accessors

| Method | Returns | Description |
|--------|---------|-------------|
| `getPhysics()` | `S2DPhysics&` | Box2D physics system |
| `getInputManager()` | `SInput&` | Input handling system |
| `getAudioSystem()` | `SAudio&` | Audio playback system |
| `getRenderer()` | `SRenderer&` | Rendering system |
| `getParticleSystem()` | `SParticle&` | Particle effects system |
| `getObjectivesSystem()` | `SObjectives&` | Objectives runtime system (quests/objectives) |
| `getObjectiveRegistry()` | `ObjectiveRegistry&` | Loaded objective definitions (data-driven) |
| `world()` | `World&` | Entity/component management |
| `createEntity()` | `Entity` | Create a new entity |

### Game Loop

```cpp
while (engine.is_running()) {
    engine.update(deltaTime);
    engine.render();
}
```

Notes:
- `GameEngine::readInputs()` exists but is currently a no-op; input polling happens inside `engine.update(dt)` via `SInput`.
- There is currently no `GameEngine::getCamera()` accessor; use `Systems::SystemLocator::camera()`.

---

## World

`World` is the main ECS orchestration API for creating entities and attaching/querying components.

```cpp
#include <World.h>

World& world = engine.world();
Entity e = world.createEntity();

world.components().add<Components::CTransform>(e);
```

### Structural changes (command buffer)

If you need to add/remove components or destroy/spawn entities while iterating, use the queued APIs:

- `world.queueAdd<T>(entity, ...)`
- `world.queueRemove<T>(entity)`
- `world.queueDestroy(entity)`
- `world.queueSpawn(components...)`

The engine flushes queued structural commands once per frame between system stages.

### EventBus (global, staged)

The world owns a global `EventBus`, accessible via:

```cpp
auto& bus = world.events();
```

**Subscribe** (returns a token you can later unsubscribe):

```cpp
#include <EventBus.h>

SubscriptionToken token = world.events().subscribe<InputEvent>(
        [&](const InputEvent& e, World& eventWorld)
        {
                (void)e;
                (void)eventWorld;
        });
```

**RAII subscription** (recommended in scripts/systems):

```cpp
ScopedSubscription sub(world.events(), token);
```

**Emit** (enqueue):

```cpp
world.events().emit<MyEvent>(MyEvent{/*...*/});
```

**Dispatch** is staged and controlled by the engine loop:
- `EventStage::PreFlush` is pumped immediately before `World::flushCommandBuffer()`.
- `EventStage::PostFlush` is pumped at the end of `GameEngine::update()`.

If a handler needs to make structural ECS changes, use the queued APIs (`world.queueAdd`, `world.queueRemove`, etc.).

### Type-name registry (diagnostics/tooling)

The world can map C++ component types to stable string names:

- `world.registerTypeName<T>("CTransform")`
- `world.getTypeName<T>()`
- `world.getTypeFromName("CTransform")`

---

## Objectives (Quests)

The engine includes a lightweight, data-driven objectives/quests system.

High-level pieces:
- `Objectives::ObjectiveRegistry` loads authored definitions from JSON.
- `Systems::SObjectives` consumes objective events and updates runtime state.
- Runtime state lives in `Components::CObjectives` (typically attached to a single “state” entity).

### Loading objective definitions

```cpp
#include <ObjectiveRegistry.h>

std::vector<std::string> errors;
const bool ok = engine.getObjectiveRegistry().loadFromDirectory("assets/objectives", &errors);
```

Notes:
- Loads `*.json` files from the directory (non-recursive).
- Each file may contain either a single JSON object or a JSON array of objects.
- Each objective requires `id`, `title`, `description`.

### Runtime state component

```cpp
#include <CObjectives.h>

Entity state = world.createEntity();
world.components().add<Components::CObjectives>(state);
```

`CObjectives` stores:
- Objective instances (status, counters, prerequisites, title/description)
- Objective-manager state (`managerCounters`, `managerFlags`) used for activation conditions

### Driving objectives (EventBus)

Objectives are driven via `World::events()`.

```cpp
#include <ObjectiveEvents.h>

world.events().emit(Objectives::ObjectiveActivate{"example.objective.boat.move_forward"});
world.events().emit(Objectives::ObjectiveSignal{"example.signal.boat.move_forward"});
world.events().emit(Objectives::ObjectiveManagerFlagSet{"tutorial_started", true});
world.events().emit(Objectives::ObjectiveManagerCounterIncrement{"barrels_hit", 1});
world.events().emit(Objectives::ObjectiveCounterIncrement{"some.objective", "count", 1});
world.events().emit(Objectives::ObjectiveComplete{"some.objective"});
```

Event types:
- `ObjectiveActivate` – request activation; `SObjectives` enforces prerequisites + `activationConditions`.
- `ObjectiveSignal` – a generic named signal; used when a definition’s progression mode is `signals` (optionally counted via `progression.count`).
- `ObjectiveCounterIncrement` / `ObjectiveComplete` – targeted updates to a specific objective instance.
- `ObjectiveManagerFlagSet` / `ObjectiveManagerCounterIncrement` – update manager-level state used by activation conditions.

### Authoring: prerequisites, activation conditions, and progression

Definitions support:
- `prerequisites`: list of objective IDs that must be completed before activation
- `activationConditions`: AND-list of manager conditions (`FlagSet`, `CounterAtLeast`)
- `progression.mode`: `targeted` (game code increments/completes objectives), `signals` (matching `ObjectiveSignal.signalId` advances objectives), or `triggers` (reacts to physics trigger events)

Signal progression supports optional counting:
- `progression.signals`: array of accepted signal IDs
- `progression.count`: optional integer threshold (default: `1`).
        - If `count == 1` (or missing), the objective completes on the first matching signal.
        - If `count > 1`, `SObjectives` accumulates matching signal occurrences and completes the objective once the total occurrences across all configured `progression.signals` reaches `count`.

Example (counted signal objective):

```json
{
        "id": "example.objective.boat.hit_30_barrels",
        "title": "Hit 30 Barrels",
        "description": "Bump into barrels 30 times.",
        "progression": {
                "mode": "signals",
                "count": 30,
                "signals": ["example.signal.boat.hit_30_barrels"]
        }
}
```

For repeated actions (e.g., “hit 30 barrels”), emit the corresponding `ObjectiveSignal` once per occurrence.

Trigger progression rules reference trigger entities by `Components::CName` (string) via `triggerName`.

### Determinism

Objective-related events are queued and delivered through the staged `EventBus`.
`SObjectives` collects incoming events and applies changes once per update tick (not inside event handlers).

---

## SaveGame (Serialization)

The engine ships with a minimal JSON save/load utility:

```cpp
#include <SaveGame.h>

Systems::SaveGame::saveWorld(world, "slot1");
Systems::SaveGame::loadWorld(world, "slot1", Systems::LoadMode::ReplaceWorld);
```

### Load modes

- `LoadMode::ReplaceWorld`: clears the world before loading
- `LoadMode::AppendWorld`: leaves existing entities and appends loaded entities

### Save path

Saves to `<exe_dir>/saved_games/<slotName>.json` (adds `.json` if missing).

### Format (v1)

Root keys:
- `format`: `"GameEngineSave"`
- `version`: `1`
- `engine`: `{ "name": "GameEngine", "semver": "0.1.0" }`
- `createdUtc`: ISO-8601 UTC timestamp
- `entities`: array of entities

Each entity:
- `id`: string (used to resolve cross-entity references)
- `components`: array of `{ "type": <stableName>, "data": { ... } }`

### Supported built-in component types

The built-in JSON serializers currently support:

`CTransform`, `CRenderable`, `CName`, `CTexture`, `CShader`, `CMaterial`, `CPhysicsBody2D`, `CCollider2D`,
`CInputController`, `CAudioSource`, `CAudioListener`, `CAudioSettings`, `CCamera`, `CParticleEmitter`, `CNativeScript`,
`CObjectives`.

Notes:
- Unknown component `type` values are skipped during load.
- Missing fields are tolerated; defaults remain.
- `CInputController.actionStates` is runtime-only and is not persisted.
- `CAudioSource.playRequested/stopRequested` is runtime-only and is not persisted.
- `CParticleEmitter` runtime particle state is not persisted (configuration is).
- `CObjectives` persists objective runtime state (objective statuses/counters + manager flags/counters).

### Native script persistence

`CNativeScript` saves:
- `scriptType` (string)
- optional `fields` object (script-defined)

To recreate script instances on load, register your script with the runtime registry:

```cpp
#include <ScriptTypeRegistry.h>

Serialization::ScriptTypeRegistry::instance().registerScript<MyScript>("MyScript");
```

To persist custom fields, implement `Components::ISerializableScript` and use `ScriptFieldWriter/Reader`.

---

## Components

All components are in the `Components` namespace.

```cpp
#include <Components.h>
using namespace Components;
```

### CTransform

Position, velocity, scale, and rotation data.

```cpp
auto* transform = world.components().add<CTransform>(entity);
```

| Method | Description |
|--------|-------------|
| `getPosition()` / `setPosition(Vec2)` | World position (meters) |
| `getVelocity()` / `setVelocity(Vec2)` | Velocity (m/s) |
| `getScale()` / `setScale(Vec2)` | Scale multiplier |
| `getRotation()` / `setRotation(float)` | Rotation (radians) |

---

### CRenderable

Visual representation for rendering.

```cpp
auto* renderable = world.components().add<CRenderable>(entity);
renderable->setVisualType(VisualType::Circle);
renderable->setColor(Color::Red);
```

**VisualType enum:**
- `None` - Invisible
- `Rectangle` - Rectangle shape
- `Circle` - Circle shape
- `Sprite` - Textured sprite
- `Line` - Line primitive
- `Custom` - Custom rendering

| Method | Description |
|--------|-------------|
| `getVisualType()` / `setVisualType(VisualType)` | Shape type |
| `getColor()` / `setColor(Color)` | Fill color |
| `getZIndex()` / `setZIndex(int)` | Render layer order |
| `isVisible()` / `setVisible(bool)` | Visibility toggle |
| `setLineStart(Vec2)` / `setLineEnd(Vec2)` | Line endpoints |
| `setLineThickness(float)` | Line width |

---

### CPhysicsBody2D

Box2D rigid body configuration.

```cpp
auto* body = world.components().add<CPhysicsBody2D>(entity);
body->setBodyType(BodyType::Dynamic);
```

**BodyType enum:**
- `Static` - Immovable (walls, ground)
- `Kinematic` - Moved by velocity, not forces
- `Dynamic` - Full physics simulation

| Method | Description |
|--------|-------------|
| `getBodyType()` / `setBodyType(BodyType)` | Body type |
| `getDensity()` / `setDensity(float)` | Mass density |
| `getFriction()` / `setFriction(float)` | Surface friction |
| `getRestitution()` / `setRestitution(float)` | Bounciness |

| Property | Default | Description |
|----------|---------|-------------|
| `fixedRotation` | `false` | Prevent rotation |
| `linearDamping` | `0.25` | Linear velocity damping |
| `angularDamping` | `0.10` | Angular velocity damping |
| `gravityScale` | `1.0` | Gravity multiplier |

---

### CCollider2D

Collision shape definition. Supports multiple fixtures per entity.

```cpp
auto* collider = world.components().add<CCollider2D>(entity);
collider->createCircle(0.5f);  // radius in meters
```

**ColliderShape enum:**
- `Circle`
- `Box`
- `Polygon`
- `Segment`
- `ChainSegment`

| Method | Description |
|--------|-------------|
| `createCircle(radius, center)` | Circle collider |
| `createBox(halfWidth, halfHeight)` | Box collider |
| `createPolygon(vertices, radius)` | Convex polygon |
| `createSegment(point1, point2)` | Line segment |
| `addPolygon(vertices)` | Add additional polygon fixture |
| `addSegment(point1, point2)` | Add additional segment |
| `setIsSensor(bool)` | Trigger (no collision response) |
| `setDensity(float)` | Mass density |
| `setFriction(float)` | Surface friction |
| `setRestitution(float)` | Bounciness |

Notes:
- When `setIsSensor(true)` is enabled, the physics system emits trigger events via the global `EventBus`:
        `Physics::TriggerEnter` and `Physics::TriggerExit`.

---

### CMaterial

Visual material properties.

```cpp
auto* material = world.components().add<CMaterial>(entity);
material->setTint(Color::Blue);
material->setOpacity(0.8f);
```

**BlendMode enum:**
- `Alpha` - Standard transparency
- `Add` - Additive blending
- `Multiply` - Multiplicative
- `None` - No blending

| Method | Description |
|--------|-------------|
| `getTint()` / `setTint(Color)` | Color tint |
| `getBlendMode()` / `setBlendMode(BlendMode)` | Blend mode |
| `getOpacity()` / `setOpacity(float)` | Opacity (0-1) |

---

### CTexture

Texture resource reference.

```cpp
auto* texture = world.components().add<CTexture>(entity);
texture->setTexturePath("assets/player.png");
```

| Method | Description |
|--------|-------------|
| `getTexturePath()` / `setTexturePath(string)` | Texture file path |

---

### CShader

Shader program reference.

```cpp
auto* shader = world.components().add<CShader>(entity);
shader->setVertexShaderPath("shaders/vert.glsl");
shader->setFragmentShaderPath("shaders/frag.glsl");
```

| Method | Description |
|--------|-------------|
| `getVertexShaderPath()` / `setVertexShaderPath(string)` | Vertex shader path |
| `getFragmentShaderPath()` / `setFragmentShaderPath(string)` | Fragment shader path |

---

### CName

Entity naming for identification.

```cpp
auto* name = world.components().add<CName>(entity, "Player");
```

| Method | Description |
|--------|-------------|
| `getName()` / `setName(string)` | Entity name |

---

### CCamera

Camera configuration.

```cpp
auto* camera = world.components().add<CCamera>(entity);
camera->worldHeight = 10.0f;
camera->followTarget = playerEntity;
```

| Property | Type | Description |
|----------|------|-------------|
| `name` | `string` | Camera identifier |
| `enabled` | `bool` | Active state |
| `zoom` | `float` | Zoom level |
| `worldHeight` | `float` | View height in meters |
| `position` | `Vec2` | Camera position |
| `followTarget` | `Entity` | Entity to follow |
| `followEnabled` | `bool` | Enable following |
| `followOffset` | `Vec2` | Follow offset |

---

### CInputController

Entity-specific input handling.

```cpp
auto* input = world.components().add<CInputController>(entity);
```

| Method | Description |
|--------|-------------|
| `isActionActive(string)` | Check if action is Pressed or Held |

| Property | Type | Description |
|----------|------|-------------|
| `bindings` | `map` | Action name → binding list |
| `actionStates` | `map` | Action name → current state |

---

### CAudioSource

Audio playback on entities.

```cpp
auto* audio = world.components().add<CAudioSource>(entity);
audio->clipId = "explosion";
audio->playRequested = true;
```

| Property | Type | Description |
|----------|------|-------------|
| `clipId` | `string` | Sound effect ID |
| `volume` | `float` | Playback volume |
| `loop` | `bool` | Loop playback |
| `playRequested` | `bool` | Trigger play |
| `stopRequested` | `bool` | Trigger stop |

---

### CAudioListener

Marks entity as audio listener.

```cpp
auto* listener = world.components().add<CAudioListener>(entity);
```

| Property | Type | Description |
|----------|------|-------------|
| `masterVolume` | `float` | Master volume |
| `musicVolume` | `float` | Music volume |

---

### CParticleEmitter

Particle effect emitter.

```cpp
auto* emitter = world.components().add<CParticleEmitter>(entity);
emitter->setEmissionRate(50.0f);
emitter->setStartColor(Color::Yellow);
emitter->setEndColor(Color::Red);
```

**EmissionShape enum:**
- `Point` - Single point
- `Circle` - Circle edge
- `Rectangle` - Rectangle edges
- `Line` - Line segment
- `Polygon` - Polygon edges

| Method | Description |
|--------|-------------|
| `setActive(bool)` | Enable/disable emitter |
| `setDirection(Vec2)` | Emission direction |
| `setSpreadAngle(float)` | Spread angle (radians) |
| `setMinSpeed(float)` / `setMaxSpeed(float)` | Speed range |
| `setMinLifetime(float)` / `setMaxLifetime(float)` | Lifetime range |
| `setMinSize(float)` / `setMaxSize(float)` | Size range |
| `setEmissionRate(float)` | Particles per second |
| `setStartColor(Color)` / `setEndColor(Color)` | Color gradient |
| `setStartAlpha(float)` / `setEndAlpha(float)` | Alpha fade |
| `setGravity(Vec2)` | Particle gravity |

---

### CNativeScript

`CNativeScript` is the primary way to attach **custom per-entity behaviour** to the engine update loop.

At runtime, scripts are executed by the `Systems::SScript` system (created by `GameEngine` and run early in the frame).

#### Lifecycle

Each script instance has two callbacks:

- `onCreate(Entity self, World& world)`
    - Called **once** the first time the engine sees a bound script instance.
    - Use this for setup (adding components, caching entity IDs, loading initial state).
- `onUpdate(float deltaTime, Entity self, World& world)`
    - Called **every frame** while the entity is alive and the script is bound.
    - Runs with the engine's variable `deltaTime`.

Under the hood, the component stores:

- `std::unique_ptr<INativeScript> instance` (ownership of your script object)
- `bool created` (whether `onCreate` has run yet)

Calling `CNativeScript::bind<T>(args...)` constructs a new `T` and resets `created = false`, so the next update will run `onCreate` again.

#### Execution model (important)

- `SScript` snapshots the list of scripted entities **before** running any scripts.
    - This means your script can safely spawn entities / add scripts during `onCreate` or `onUpdate` without breaking iteration.
    - Newly created scripted entities will start running on the **next** frame (because of the snapshot).
- `onCreate` may trigger component-store reallocations; the engine re-fetches the `CNativeScript` component after `onCreate` before marking it created.
- Update order in the engine is:
        - **Input → Scripts → Objectives → Physics → Camera → Particles → Audio**

#### Defining a script

```cpp
#include <CNativeScript.h>
#include <Components.h>

class PlayerController final : public Components::INativeScript
{
public:
        void onCreate(Entity self, World& world) override
        {
                // One-time setup: ensure required components exist
                if (!world.components().tryGet<Components::CTransform>(self))
                {
                        world.components().add<Components::CTransform>(self);
                }
        }

        void onUpdate(float deltaTime, Entity self, World& world) override
        {
                auto* transform = world.components().tryGet<Components::CTransform>(self);
                if (!transform)
                {
                        return;
                }

                // Example behaviour (move right at 2 m/s)
                transform->setPosition(transform->getPosition() + Vec2(2.0f * deltaTime, 0.0f));
        }
};
```

#### Binding a script to an entity

```cpp
auto* script = world.components().add<Components::CNativeScript>(entity);
script->bind<PlayerController>();
```

You can also pass constructor arguments:

```cpp
class Spawner final : public Components::INativeScript
{
public:
        explicit Spawner(int count) : m_count(count) {}
        void onUpdate(float, Entity, World&) override {}
private:
        int m_count;
};

auto* script = world.components().add<Components::CNativeScript>(entity);
script->bind<Spawner>(10);
```

#### Practical guidance

- Prefer storing **Entity IDs** over raw pointers/references to components; re-acquire components via `tryGet` when needed.
- Use `onCreate` for one-time initialization and `onUpdate` for frame logic.
- If your behaviour needs to interact with physics, you typically modify component data (e.g., `CTransform`, `CPhysicsBody2D`) and let `S2DPhysics` apply simulation in its fixed-timestep step.

---

## Systems

All systems are accessed through the `GameEngine` instance.

### SRenderer

Rendering system with **SFML 3.x** backend.

```cpp
auto& renderer = engine.getRenderer();
```

| Method | Description |
|--------|-------------|
| `clear(Color)` | Clear screen |
| `display()` | Display frame |
| `isWindowOpen()` | Check window state |
| `getWindow()` | Get SFML window (for ImGui) |
| `loadTexture(path)` | Load and cache texture |
| `loadShader(vertex, fragment)` | Load and compile shader |

---

### S2DPhysics

Box2D physics system.

```cpp
auto& physics = engine.getPhysics();
```

| Method | Description |
|--------|-------------|
| `setGravity(b2Vec2)` | Set world gravity |
| `getGravity()` | Get current gravity |
| `setTimeStep(float)` | Set physics timestep |
| `setSubStepCount(int)` | Set sub-step count |
| `applyForce(entity, force)` | Apply force to body |
| `applyImpulse(entity, impulse)` | Apply impulse to body |
| `setLinearVelocity(entity, velocity)` | Set body velocity |
| `getLinearVelocity(entity)` | Get body velocity |

#### Trigger events (sensors)

If a collider is configured as a sensor (`CCollider2D::setIsSensor(true)`), Box2D generates sensor begin/end events.
`S2DPhysics` converts those to engine events:

```cpp
#include <TriggerEvents.h>

world.events().subscribe<Physics::TriggerEnter>([](const Physics::TriggerEnter& ev, World&){
        // ev.triggerEntity = the sensor entity
        // ev.otherEntity   = the visiting entity
});
```

Events are enqueued and delivered through the staged `EventBus` (see `World` / EventBus section).

---

### SAudio

**SFML 3.x**-based audio system.

```cpp
auto& audio = engine.getAudioSystem();
```

| Method | Description |
|--------|-------------|
| `loadSound(id, filepath, type)` | Load audio file |
| `playSfx(entity, id, loop, volume)` | Play sound effect |
| `stopSfx(entity)` | Stop entity's sound |
| `playMusic(id, loop)` | Play music track |
| `stopMusic()` | Stop music |
| `pauseMusic()` / `resumeMusic()` | Pause/resume music |
| `setMasterVolume(float)` | Set master volume |
| `setMusicVolume(float)` | Set music volume |

---

### SInput

Input handling system.

```cpp
auto& input = engine.getInputManager();
```

| Method | Description |
|--------|-------------|
| `isKeyDown(KeyCode)` | Key currently held |
| `wasKeyPressed(KeyCode)` | Key just pressed |
| `wasKeyReleased(KeyCode)` | Key just released |
| `isMouseDown(MouseButton)` | Mouse button held |
| `wasMousePressed(MouseButton)` | Mouse button just pressed |
| `getMousePositionWindow()` | Mouse position in window |
| `bindAction(name, binding)` | Bind action to input |
| `unbindAction(name)` | Remove action binding |
| `getActionState(name)` | Get action state |
| `setPassToImGui(bool)` | Enable/disable ImGui input |

---

### SParticle

Particle effects system.

```cpp
auto& particles = engine.getParticleSystem();
```

Particles are managed through `CParticleEmitter` components. The system automatically updates and renders particles for all entities with emitters.

---

## WindowConfig

Window initialization settings.

```cpp
WindowConfig config;
config.width = 1280;
config.height = 720;
config.title = "My Game";
config.vsync = true;
config.frameLimit = 60;
config.fullscreen = false;
config.antialiasing = 4;
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `width` | `unsigned int` | `800` | Window width (pixels) |
| `height` | `unsigned int` | `600` | Window height (pixels) |
| `title` | `string` | `"Game Engine"` | Window title |
| `fullscreen` | `bool` | `false` | Fullscreen mode |
| `vsync` | `bool` | `true` | Vertical sync |
| `frameLimit` | `unsigned int` | `0` | FPS limit (0 = unlimited) |
| `antialiasing` | `unsigned int` | `0` | AA level (0, 2, 4, 8, 16) |


## Related Docs
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Components](Components)
- [Systems](Systems)