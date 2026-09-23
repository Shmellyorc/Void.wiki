# VOID Engine

Welcome to the VOID Engine wiki.

**VOID is a modular, extensible 2D game framework for .NET.** It provides the systems most games need without forcing you into a large all-in-one engine.

VOID gives you the foundation, exposes the pieces, and stays out of your way.

---

## Start Here

| I want to... | Go here |
|---|---|
| Create my first VOID game | [Getting Started](Getting-Started) |
| Understand the game loop | [Game Class](Game-Class) |
| Draw sprites, text, and primitives | [Rendering](Rendering) |
| Compare VOID rendering performance with MonoGame | [Performance Benchmarks](Performance-Benchmarks) |
| Move, zoom, rotate, or convert camera coordinates | [Camera](Camera) |
| Configure windows, monitors, and fullscreen | [Window & Displays](Window-and-Displays) |
| Write or plug in another renderer | [Custom Renderers](Custom-Renderers) |
| Load textures, sounds, maps, and shaders | [Asset Management](Asset-Management) |
| Package assets | [Asset Packer](Asset-Packer) |
| Set up input | [Input](Input) |
| Build gameplay state logic | [State Machine](State-Machine) |
| Play and manage audio | [Audio](Audio) |
| Extend VOID without forking it | [Extensibility](Extensibility) |
| Upgrade an older VOID project | [Migrating to 2.0](Migrating-to-2.0) |

---

## What VOID Includes

- Batched sprite, text, and primitive rendering
- Renderer-neutral scissor clipping for batched drawing
- Automatic texture atlasing and incremental defragmentation
- Renderer-neutral graphics contracts with a pluggable renderer backend
- Matrix-driven cameras with zoom, rotation, bounds, culling, and coordinate conversion
- SDL3-backed windowing, displays, keyboard, mouse, and gamepads
- Built-in Silk.NET OpenGL renderer
- Silk.NET OpenAL audio with pooled sound instances
- Mount-based asset system with caching and eviction
- Encrypted/compressed asset packs and packing CLI
- Save/load system
- Coroutines, tweens, waits, and sequencing
- Coroutine-based finite state machines with transitions, history, pause/resume, and lifecycle callbacks
- A*, Dijkstra, BFS, and flow-field pathfinding
- Async logging with extensible sinks
- LDtk map support
- Reflection-based discovery and runtime instance helpers
- Math, collision, random, text, file, and other helper libraries

---

## Rendering Stack

VOID's built-in renderer no longer depends on SFML.

The current stack is:

| Layer | Implementation |
|---|---|
| Platform / window / displays / input | SDL3-CS |
| Built-in graphics backend | Silk.NET.OpenGL |
| Audio backend | Silk.NET.OpenAL |
| Encoded audio decoding | NAudio.SoundFile |

Normal game code does **not** need to use SDL or Silk.NET directly.

The renderer itself is replaceable through VOID's public renderer contracts. A custom backend can be registered with `GameSettings.SetRenderer(...)` without changing the rest of the engine.

See [Rendering](Rendering) for normal game rendering and [Custom Renderers](Custom-Renderers) if you want to build another backend.

For measured 2D rendering results, test methodology, allocation data, and a direct MonoGame comparison, see [Performance Benchmarks](Performance-Benchmarks).

---

## Quick Install

### Project Template

```bash
dotnet new install Void.Templates
dotnet new voidgame -n MyGame
cd MyGame
dotnet run
```

### Engine Only

```bash
dotnet add package Void.Engine
```

### Asset Packer CLI

```bash
dotnet tool install --global Void.Packer.CLI
```

---

## Packages

| Package | Version |
|---|---:|
| [Void.Engine](https://www.nuget.org/packages/Void.Engine) | 2.2.0 |
| [Void.Packer](https://www.nuget.org/packages/Void.Packer) | 1.0.1 |
| [Void.Packer.CLI](https://www.nuget.org/packages/Void.Packer.CLI) | 1.0.1 |
| [Void.Templates](https://www.nuget.org/packages/Void.Templates) | 1.0.1 |

---

## The Idea Behind VOID

VOID sits between a bare framework and a large editor-driven engine.

It gives you reusable systems so you do not have to rebuild the same infrastructure for every game, while keeping important parts open to replacement.

Examples:

- Replace the atlas packer with your own `IAtlasPacker`
- Add a custom asset source through `IMount`
- Add a custom log destination through `ILogSink`
- Discover your own gameplay types with `[Discoverable]`
- Replace the entire graphics backend with `IRendererBackend`

Read more in [Philosophy](Philosophy) and [Extensibility](Extensibility).

---

**[GitHub Repository](https://github.com/Shmellyorc/Void)**
