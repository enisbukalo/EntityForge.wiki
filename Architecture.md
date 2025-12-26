# Architecture

This engine is a lightweight C++17 **2D ECS (Entity–Component–System)** framework with an **SFML 3.x** rendering backend and Box2D (v3) physics.

The core idea is:
- **Entities** are just IDs.
- **Components** are (mostly) data-only structs.
- **Systems** run each frame and operate over entities that have specific components.

---

## Core Concepts

### Entity

An `Entity` is a small handle: `(index, generation)`.
- `index` identifies the slot.
- `generation` increments when an entity is destroyed, preventing stale handles from being treated as valid.

This gives you stable IDs with cheap validity checks.

### World

`World` is the main orchestration API you interact with.

Key responsibilities:
- Create/destroy entities
- Add/remove/query components
- Expose iteration helpers (`view`, `view2`, `view3`, sorted views)
- Provide a **command buffer** for deferred structural changes

Most of the work is implemented by the underlying `Registry`, but `World` keeps the public API explicit and safe.

### Registry (Storage)

The `Registry` owns:
- An `EntityManager` (entity allocation + generation tracking)
- One **ComponentStore<T>** per component type

Component storage is **dense**:
- Components live in a packed vector
- A sparse mapping maps `entity.index -> dense index`
- Removal is **swap-and-pop** for performance

This layout is cache-friendly and makes iteration fast.

---

## Structural Changes & the Command Buffer

Many systems need to spawn entities or add/remove components while iterating. Directly mutating component stores during iteration can invalidate pointers/iterators.

To avoid this, the engine supports deferred structural operations:

- `world.queueAdd<T>(entity, ...)`
- `world.queueRemove<T>(entity)`
- `world.queueDestroy(entity)`
- `world.queueSpawn(components...)`

These enqueue lambdas into an internal command buffer. The engine flushes the command buffer once per frame:

1. Run **PreFlush** systems
2. `world.flushCommandBuffer()` applies queued adds/removes/spawns
3. Run **PostFlush** systems

Practical rule:
- Use **queue*** operations when you might be changing structure during iteration (common in scripts).

---

## Systems & the Update Loop

### ISystem / stages

Systems implement `ISystem`.

Important features:
- `UpdateStage` can be `PreFlush` or `PostFlush`.
- Systems can optionally run on a fixed timestep by overriding `usesFixedTimestep()` and `fixedUpdate(...)`.

### Engine update order

The engine runs systems in a fixed order each frame:

1. `SInput`
2. `SScript`
3. `SObjectives`
4. `S2DPhysics` (**fixed timestep**)
5. `SCamera`
6. `SParticle`
7. `SAudio` (runs in **PostFlush** stage)

Rendering is separate: `GameEngine::render()` calls `SRenderer` to draw the current world state.

### Fixed timestep physics

Physics runs at a fixed 60Hz (the engine currently enforces `1/60` internally).

The update loop uses an accumulator:
- Variable `deltaTime` is accumulated
- Physics steps are executed while accumulator ≥ fixed timestep
- Accumulator is capped to prevent a “spiral of death”

This keeps Box2D simulation stable and deterministic relative to the fixed step.

#### Trigger events (sensors)

For colliders configured as sensors (`CCollider2D::setIsSensor(true)`), Box2D produces sensor begin/end events.
During the physics step, `S2DPhysics` reads Box2D’s sensor event buffer and emits engine events:

- `Physics::TriggerEnter { triggerEntity, otherEntity }`
- `Physics::TriggerExit { triggerEntity, otherEntity }`

These are emitted to `World::events()` and delivered via the staged `EventBus`.

Note: the `triggerEntity` is the sensor shape’s owning entity; the other entity is the “visitor” touching the sensor.

---

## Objectives (Quests)

The engine includes a lightweight objectives/quests system designed to be deterministic and data-driven.

Key pieces:
- `Objectives::ObjectiveRegistry` loads authored objective definitions from JSON.
- `Systems::SObjectives` updates objective runtime state.
- Objective runtime state is stored in `Components::CObjectives` (typically attached to a single “ObjectiveState” entity).

### Deterministic update model

The objectives system integrates with the staged `EventBus`:
- Game code/scripts emit objective events via `World::events().emit(...)`.
- `SObjectives` subscribes to these events but does not mutate the world inside the event handlers.
- Instead it queues incoming objective/trigger events and applies them once per `SObjectives::update()`.

This makes objective progression deterministic and avoids structural changes during event delivery.

### Activation and progression

Definitions support:
- `prerequisites`: objective IDs that must already be completed
- `activationConditions`: manager-level flags/counters (AND semantics)
- progression modes:
	- `targeted`: game code directly increments/completes objectives
	- `signals`: named signals complete objectives (optionally counted via a `progression.count` threshold)
	- `triggers`: physics trigger enter/exit drives completion/counters

Trigger progression rules reference trigger entities by `Components::CName` (string) via a `triggerName` field.

### Persistence

`Components::CObjectives` is included in SaveGame serialization, so objective statuses/counters and manager state round-trip through save/load.

---

## Scripting (CNativeScript)

Custom per-entity behaviour is provided via `Components::CNativeScript` and executed by `Systems::SScript`.

Key architectural points:
- Script entities are snapshotted before running scripts, so scripts can safely spawn entities / add scripts.
- `onCreate(...)` runs once per bound script instance; `onUpdate(...)` runs every frame.
- For *fixed-step* gameplay logic (e.g., applying forces), you can use `S2DPhysics::setFixedUpdateCallback(...)`.

See the scripting section in the API reference for the detailed behaviour and best practices.

---

## Diagram: Component → System interaction (example)

GitHub Wiki Markdown doesn’t reliably render Mermaid diagrams, so this is a plain text diagram.

This example mirrors a common pattern: input updates a data component, scripts read it, and physics runs at a fixed timestep.

```
Frame Update Order
-----------------
	SInput  -> updates per-frame input state
	SScript -> runs CNativeScript::onCreate/onUpdate
	S2DPhysics (fixed) -> steps Box2D + runs fixed callbacks


Data flow for one entity
------------------------
	[Entity]
		 |
		 +--> (CInputController) <--- written by SInput
		 |
		 +--> (CNativeScript)    <--- executed by SScript
		 |        |
		 |        +--> reads CInputController.actionStates
		 |        +--> may call S2DPhysics::setFixedUpdateCallback(entity, ...)
		 |
		 +--> (CPhysicsBody2D) + (CCollider2D) <--- consumed by S2DPhysics
		 |
		 +--> (CTransform) <--- synced to/from physics by S2DPhysics
```

Tip: if you want a true visual diagram in the wiki, the most compatible approach is to add an image (PNG/SVG) to the wiki repo and embed it with standard Markdown.

---

## Service Access (SystemLocator)

In addition to accessing systems through `GameEngine` accessors, the engine provides `Systems::SystemLocator` as a global service locator:
- `SystemLocator::physics()`, `renderer()`, `input()`, etc.

This is useful for accessing systems inside scripts without threading an engine reference everywhere.

Tradeoff:
- Convenient for gameplay code
- Couples code to global state (use intentionally)

---

## Coordinate Conventions

The engine follows a consistent physics-first convention:
- World units are **meters**
- Box2D uses **Y-up** (positive Y is upward)
- Rendering uses a scale factor (default: **100 pixels = 1 meter**)

Systems that bridge physics and rendering handle coordinate conversion internally.

---

## Serialization (SaveGame)

The engine includes a minimal JSON save/load utility: `Systems::SaveGame`.

High-level behavior:
- Save writes a single JSON document containing a list of entities, each with a stable string `id` and a list of `{ type, data }` component objects.
- Load runs in two passes:
	1) Create all entities and build a mapping `savedId -> Entity`
	2) Deserialize components and resolve entity references (e.g., `CCamera.followTarget`) via that mapping

Implementation pieces:
- `Serialization::ComponentSerializationRegistry` holds `{ stableName, has, serialize, deserialize }` functions for each supported component type.
- `Serialization::registerBuiltInJsonComponentSerializers(...)` registers the built-in engine components.
- Script save/load uses:
	- `Serialization::ScriptTypeRegistry` to map `scriptType` (stable string) -> factory function
	- `Components::ISerializableScript` + `Serialization::ScriptFieldWriter/Reader` to round-trip user-selected script fields

Compatibility characteristics:
- Unknown component `type` values are skipped during load.
- Component deserializers are tolerant of missing fields (defaults remain).

Save files are written to `<exe_dir>/saved_games/<slot>.json`.

---

## Extending the Engine

### Add a new component

- Create a new component struct under `include/components/`
- Add it to the umbrella header `include/components/Components.h`
- Register its stable name in `GameEngine::registerComponentTypes()` if you want diagnostics/tooling support.

Note: the current `SaveGame` implementation serializes a fixed set of built-in components; there is not yet a public API for games to plug custom component serializers into `SaveGame`.

### Add a new system

- Implement a class deriving from `Systems::System`
- Decide its `UpdateStage` (`PreFlush` or `PostFlush`)
- Add it to the engine’s system order (and optionally expose it via `GameEngine` / `SystemLocator`)

---

## Related Docs

- [Getting Started](Getting-Started)
- [API Reference](API)
