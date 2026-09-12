# Philosophy

VOID is built around a simple idea:

> **Give developers a solid foundation, expose the important pieces, and stay out of the way.**

## The Middle Ground

Large engines can provide almost everything, but that also means accepting a lot of architecture and workflow that may not fit your game.

Very low-level frameworks provide complete freedom, but they can leave you rebuilding the same infrastructure for every project.

VOID sits in the middle.

It provides practical systems such as:

- rendering
- assets
- input
- audio
- saving
- pathfinding
- coroutines
- logging
- window/display management
- LDtk loading
- utility/math systems

while keeping major pieces replaceable.

## Extend, Don't Modify

The preferred VOID workflow is:

```text
use the built-in system
        or
implement a public extension point
        ↓
register your version
        ↓
keep your game code separate from engine internals
```

Examples:

```csharp
GameSettings.Instance
    .SetAtlasPacker(typeof(MyPacker));

GameSettings.Instance
    .SetRenderer(() => new MyRenderer());

AssetManager.Instance
    .AddMountToStart(new MyMount());

Logger.Instance
    .AddSink(new MyLogSink());
```

The more your custom behavior can live outside the engine source, the easier it is to update VOID later.

## Rendering Is a Good Example

VOID's current built-in stack uses:

- SDL3-CS for the platform/window/input layer
- Silk.NET.OpenGL for the built-in graphics backend
- Silk.NET.OpenAL for audio

but normal game code does not need to depend on those implementation details.

The renderer is selected behind `IRendererBackend`, and GPU resources are abstracted behind renderer-neutral interfaces.

That means "VOID uses OpenGL" does not have to mean "every VOID game is permanently tied to OpenGL."

See [Custom Renderers](Custom-Renderers).

## Useful Defaults, Not Mandatory Architecture

VOID has opinions where a useful default saves work:

- an automatic texture atlas
- an OpenGL renderer
- a mount-based asset manager
- an async logger
- a coroutine manager
- pooled audio
- a default font
- a project template

But the goal is not to make your game look like VOID's internal architecture.

Your game can still organize gameplay however you prefer.

## Asset Packaging

VOID's pack system provides authenticated encryption, optional compression, chunked reading, integrity checks, and mount integration.

It is useful for distribution and for raising the effort required for casual asset extraction.

No client-side asset format can make data that must ultimately be used by the game impossible for a determined attacker to recover. VOID treats packaging as practical protection and distribution infrastructure, not magic DRM.

See [Asset Packer](Asset-Packer).

## Small Surface, Strong Building Blocks

VOID does not need to contain every possible gameplay system.

Physics, networking, inventory rules, dialogue design, combat architecture, and similar game-specific decisions can stay in the game or in libraries chosen by the developer.

The engine's job is to make the common foundation solid enough that you can spend more time building the part that makes your game yours.

---

**VOID gives you the foundation, exposes the pieces, and stays out of your way.**

[Back to Home](Home)
