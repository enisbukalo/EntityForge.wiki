# Getting Started

## Prerequisites (If Building From Source)

- **CMake 3.28+**
- **C++17** compatible compiler
- **SFML 3.0.2+**
- **Box2D v3.1.1**
- **spdlog v1.12.0**
- **Dear ImGui v1.91.9b**
- **ImGui-SFML v3.0**
- **nlohmann/json v3.11.3**
- **Git**

> **Note:** Dependencies are automatically fetched via CMake's FetchContent when building (**SFML is not** — you must install SFML 3.0.2+ on your system when building from source).
>
> **SFML 3.x CMake note:** The engine expects SFML 3 and uses the SFML 3 component names: `Graphics`, `Window`, `System`, `Audio`.

## Prerequisites (If Using Docker)
- **Docker**

## Building the Engine (Using Docker)

### 1. Clone the Repository

```bash
git clone https://github.com/enisbukalo/2D_Game_Engine.git
cd 2D_Game_Engine
```

### 2. Start the Docker Environment

```bash
docker compose up -d --build
```

> **Note:** The dev container includes SFML **3.0.2** for Linux builds and builds SFML **3.0.2** from source for the Windows cross-compilation toolchain.

### 3. Build the Engine

**Format & Static Analysis:**
```bash
docker compose run --rm dev format-and-analysis
```

**Format only:**
```bash
docker compose run --rm dev format-code
```

**Static analysis only:**
```bash
docker compose run --rm dev static-analysis
```

**Linux build (with tests & coverage & clean):**
```bash
docker compose run --rm dev linux-coverage
```

If you want extra build flags, you can still call the underlying script directly:
```bash
docker compose run --rm dev ./build_tools/build.sh --linux --coverage --clean
```

**Windows cross-compilation (Package To Use Made In Root Directory):**
```bash
docker compose run --rm dev windows-package
```

### Build Options

| Option | Description |
|--------|-------------|
| `-h, --help` | Show help message |
| `-t, --type TYPE` | Build type: Debug/Release (default: Debug) |
| `-s, --shared` | Build as shared library |
| `--no-tests` | Skip building and running tests |
| `-c, --clean` | Clean build directory |
| `-i, --install-prefix` | Set install prefix (default: ./package) |

## Build Output

After building, you'll find:
- **Linux package** under `package_linux/`
- **Windows package** under `package_windows/`

Within each package directory:
- **Headers** in `*/include/`
- **Libraries** in `*/lib/`
- **Binaries** in `*/bin/`

---

## Creating Your First Game (For More Details, See API Documentation)

### 1. Basic Setup

```cpp
#include <GameEngine.h>
#include <Components.h>

#include <SFML/System/Clock.hpp>

int main()
{
    // Configure window
    WindowConfig windowConfig;
    windowConfig.width      = 1600;
    windowConfig.height     = 1000;
    windowConfig.title      = "My Game";
    windowConfig.vsync      = true;
    windowConfig.frameLimit = 60;

    // Create engine with gravity (Y-up, meters/sec²)
    Vec2 gravity{0.0f, -9.81f};
    GameEngine engine(windowConfig, gravity);

    // Get the world to create entities
    World& world = engine.world();

    // Basic main loop
    sf::Clock clock;
    auto* window = engine.getRenderer().getWindow();
    while (engine.is_running() && window && window->isOpen())
    {
        const float dt = clock.restart().asSeconds();
        engine.update(dt);
        engine.render();
    }

    return 0;
}
```

Notes:
- Physics runs on a fixed **60 Hz** step internally (the engine enforces this).
- `GameEngine::readInputs()` exists but is currently a no-op; input polling happens inside `engine.update(dt)`.

### Handling input/events (recommended)

The engine exposes a world-owned, staged `EventBus` via `World::events()`.

- Subscribe with `world.events().subscribe<Event>(handler)`.
- Events are delivered only when the engine pumps the bus (staged delivery).

Example: listen to input events:

```cpp
#include <EventBus.h>
#include <InputEvents.h>

// Keep the subscription alive for as long as you want callbacks.
ScopedSubscription inputSub(
    world.events(),
    world.events().subscribe<InputEvent>(
        [&](const InputEvent& e, World& /*eventWorld*/)
        {
            if (e.type == InputEventType::KeyPressed)
            {
                // ...
            }
        }));
```

### 2. Creating an Entity

```cpp
// Create an entity
Entity player = world.createEntity();

// Add components
auto* transform = world.components().add<Components::CTransform>(player);
transform->setPosition(Vec2(5.0f, 5.0f));

auto* renderable = world.components().add<Components::CRenderable>(player);
renderable->setVisualType(Components::VisualType::Circle);
renderable->setColor(Color::Red);

// For primitive visuals (Circle/Rectangle), the renderer uses your collider size when present.
auto* collider = world.components().add<Components::CCollider2D>(player);
collider->createCircle(0.5f); // radius in meters
```

### 3. Adding Physics

```cpp
// Add a physics body
auto* body = world.components().add<Components::CPhysicsBody2D>(player);
body->setBodyType(Components::BodyType::Dynamic);
body->restitution = 0.8f;

// Collider example (circle)
auto* collider = world.components().add<Components::CCollider2D>(player);
collider->createCircle(0.5f);
```

---

## Saving and Loading (JSON)

The engine ships with a minimal JSON save/load utility:

```cpp
#include <SaveGame.h>

// Save to <exe_dir>/saved_games/slot1.json
Systems::SaveGame::saveWorld(engine.world(), "slot1");

// Load (default: replaces the current world)
Systems::SaveGame::loadWorld(engine.world(), "slot1");
```

If you use native scripts (`CNativeScript`), load-time script instantiation requires registering your script type via `Serialization::ScriptTypeRegistry` (see the API docs).

---

## Physics Convention

| Property | Value |
|----------|-------|
| Scale | 100 pixels = 1 meter |
| Box2D | Y-up (positive Y = upward), meters |
| Screen | Y-down (positive Y = downward), pixels |
| Default Gravity | 9.81 m/s² downward |

---

## Next Steps

- [API Documentation](API) - Explore full API reference
- [Architecture](Architecture) - Understand the ECS design
- [Components](Components) - Learn about built-in components
- [Systems](Systems) - Explore core systems
