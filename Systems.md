# Systems

This engine follows an ECS model: **components store data**, and **systems run behavior** over entities that have specific components.

Most users interact with systems through `GameEngine` accessors (preferred) or via `Systems::SystemLocator` (useful inside scripts where you don’t have an engine reference).

---

## System update order

Each `GameEngine::update(deltaTime)` tick runs systems in a fixed order:

1. `SInput`
2. `SScript`
3. `S2DPhysics` *(fixed timestep)*
4. `SCamera`
5. `SParticle`
6. `SAudio`

### Stages (PreFlush / PostFlush)

Systems can run in one of two stages (see `Systems::ISystem::stage()`):

- **PreFlush**: runs before the world command-buffer flush.
- **PostFlush**: runs after the flush.

In this engine, **`SAudio` runs PostFlush**; the other core systems run PreFlush.

---

## Access patterns

### From `GameEngine`

```cpp
Systems::WindowConfig window;
window.width = 1280;
window.height = 720;
window.title = "My Game";

GameEngine engine(window);

auto& renderer  = engine.getRenderer();
auto& input     = engine.getInputManager();
auto& physics   = engine.getPhysics();
auto& particle  = engine.getParticleSystem();
auto& audio     = engine.getAudioSystem();
```

### From anywhere (service locator)

```cpp
auto& renderer = Systems::SystemLocator::renderer();
auto& input    = Systems::SystemLocator::input();
auto& physics  = Systems::SystemLocator::physics();
auto& camera   = Systems::SystemLocator::camera();
auto& particle = Systems::SystemLocator::particle();
auto& audio    = Systems::SystemLocator::audio();
```

### From systems/scripts with a `World&`

If you already have access to `World& world` (for example inside `System::update(..., World&)` or a native script callback), you can subscribe to global events via the `EventBus`:

```cpp
// IMPORTANT: keep the subscription alive for as long as you want callbacks.
// In scripts, prefer the INativeScript helper (it stores ScopedSubscription internally).

class MyScript final : public Components::INativeScript
{
public:
    void onCreate(Entity /*self*/, World& world) override
    {
        subscribe<InputEvent>(world.events(),
                              [&](const InputEvent& e, World& /*eventWorld*/)
                              {
                                  // Handle input events here
                                  (void)e;
                              });
    }

    void onUpdate(float /*dt*/, Entity /*self*/, World& /*world*/) override {}
};

// Note: delivery is staged and occurs when the engine pumps events.
// If you need immediate delivery during SInput::update(), use SInput::subscribe instead (legacy).
```

---

## `SRenderer` (Rendering + window)

**Role**: Owns the **SFML 3.x** window, caches textures/shaders, and draws entities based on render-related components.

**How to access**:
- `GameEngine::getRenderer()`
- `Systems::SystemLocator::renderer()`

**Key APIs**:
- `bool initialize(const WindowConfig& config)`
- `void render(World& world)`
- `sf::RenderWindow* getWindow()` (primarily for integration such as ImGui)
- `const sf::Texture* loadTexture(const std::string& filepath)`
- `const sf::Shader* loadShader(const std::string& vertexPath, const std::string& fragmentPath)`

---

## `SInput` (Keyboard/mouse + action bindings)

**Role**: Polls SFML events, maintains key/mouse state, and supports action bindings + listeners.

**How to access**:
- `GameEngine::getInputManager()`
- `Systems::SystemLocator::input()`
 - Prefer `world.events()` for decoupled input consumers

**Key APIs**:
- `initialize(sf::RenderWindow* window, bool passToImGui = true)`
- `ListenerId subscribe(std::function<void(const InputEvent&)> cb)`
- `bool isKeyDown(KeyCode key) const`, `bool wasKeyPressed(KeyCode key) const`, `bool wasKeyReleased(KeyCode key) const`
- `BindingId bindAction(const std::string& actionName, const ActionBinding& binding)`
- `ActionState getActionState(const std::string& actionName) const`

**Notes**:
- The engine initializes input with `passToImGui = false` by default, unless you explicitly wire up ImGui.

**Global EventBus (Phase 4)**:
- `SInput` still supports immediate callbacks via `SInput::subscribe` for backward compatibility.
- `SInput` also publishes each `InputEvent` into `world.events()` for staged delivery.

---

## `SScript` (Native scripts)

**Role**: Runs per-entity native scripts stored in `Components::CNativeScript`.

**How to use**:
- Attach `Components::CNativeScript` to entities; the system is driven automatically by the engine.

**Key APIs**:
- `void update(float deltaTime, World& world)`

---

## `S2DPhysics` (Box2D world + fixed timestep)

**Role**: Owns the Box2D world and keeps entity transforms in sync with bodies/fixtures.

**How to access**:
- `GameEngine::getPhysics()`
- `Systems::SystemLocator::physics()`

**Fixed timestep**:
- `S2DPhysics::usesFixedTimestep()` returns `true`.
- The engine enforces a **60 Hz** timestep.

**Key APIs**:
- `void setGravity(const b2Vec2& gravity)`, `b2Vec2 getGravity() const`
- `void setTimeStep(float timeStep)`, `float getTimeStep() const`
- `void setSubStepCount(int subStepCount)`, `int getSubStepCount() const`
- `b2BodyId getBody(Entity entity) const`
- Queries: `queryAABB(...)`, `rayCast(...)`
- Forces/impulses: `applyForce...`, `applyLinearImpulse...`, `setLinearVelocity(...)`, etc.

### Fixed-step gameplay hooks

For fixed-step logic ("onFixedUpdate" style), bind a callback per entity:

```cpp
auto& physics = engine.getPhysics();
physics.setFixedUpdateCallback(entity,
    [&](float fixedDt)
    {
        // deterministic fixed-step logic here
    });
```

---

## `SCamera` (Follow/clamp + active camera)

**Role**: Updates camera state from `Components::CCamera` (follow/clamp) and tracks which camera is active.

**How to access**:
- `Systems::SystemLocator::camera()` (there is no `GameEngine` accessor currently)

**Key APIs**:
- `const Components::CCamera* getActiveCamera(const World& world) const`
- `const Components::CCamera* getCameraByName(const World& world, std::string_view name) const`
- `bool setActiveCamera(std::string name)`
- Projection helpers: `screenToWorld(...)`, `worldToScreen(...)`

---

## `SParticle` (Particle simulation + rendering)

**Role**: Updates particle emitters (`Components::CParticleEmitter`) and renders particles efficiently.

**How to access**:
- `GameEngine::getParticleSystem()`
- `Systems::SystemLocator::particle()`

**Key APIs**:
- `bool initialize(sf::RenderWindow* window, float pixelsPerMeter = 100.0f)`
- `void update(float deltaTime, World& world)`
- `void renderEmitter(Entity entity, sf::RenderWindow* window, World& world)`

**Notes**:
- The renderer is wired to the particle system internally via `SRenderer::setParticleSystem(...)`.

---

## `SAudio` (SFX pool + music streaming)

**Role**: SFML-audio-backed playback system: pooled SFX (`sf::Sound`) + single streaming music track (`sf::Music`).

**How to access**:
- `GameEngine::getAudioSystem()`
- `Systems::SystemLocator::audio()`

**Key APIs**:
- `bool loadSound(const std::string& id, const std::string& filepath, AudioType type)`
- `bool playSfx(Entity entity, const std::string& id, bool loop = false, float volume = 1.0f)`
- `bool playMusic(const std::string& id, bool loop = true)`
- `void setMasterVolume(float volume)`, `void setMusicVolume(float volume)`

**ECS-driven settings**:
- If any entity has `Components::CAudioSettings`, `SAudio` will apply the first one it finds (master/music/sfx volume).
- Otherwise it falls back to `Components::CAudioListener` for backward compatibility.

**Stage**:
- Runs in **PostFlush** (`Systems::UpdateStage::PostFlush`).

---

## `SaveGame` (JSON save/load utility)

**Role**: Serializes the ECS world to/from a JSON file.

**How to access**:
- `#include <SaveGame.h>`

**Key APIs**:
- `static bool saveWorld(const World& world, const std::string& slotName)`
- `static bool loadWorld(World& world, const std::string& slotName, LoadMode mode = LoadMode::ReplaceWorld)`

**Save location**:
- Saves to `<exe_dir>/saved_games/<slotName>.json` (the `.json` suffix is added if missing).

**Notes**:
- Load is tolerant: unknown component types are skipped, and missing fields fall back to component defaults.
- Native scripts (`CNativeScript`) require `Serialization::ScriptTypeRegistry` registration to recreate instances on load.

## Related Docs
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Components](Components)