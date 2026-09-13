# Getting Started

This guide gets a VOID project running with the default renderer.

You do **not** need to configure SDL3, OpenGL, or OpenAL yourself. The `Void.Engine` package handles the built-in runtime stack.

If you are upgrading an existing pre-2.0 project, read [Migrating to 2.0](Migrating-to-2.0) first.

## Prerequisites

- .NET 10 SDK

## Recommended: Use the Project Template

Install the template:

```bash
dotnet new install Void.Templates
```

Create a game:

```bash
dotnet new voidgame -n MyGame
cd MyGame
dotnet run
```

That gives you a runnable project with:

- `Program.cs`
- your `Game` subclass
- a `Content/` folder
- a project reference to `Void.Engine`

## Game Settings

VOID uses `GameSettings` as a fluent startup configuration.

A minimal setup looks like this:

```csharp
using Void.Engine;

var settings = GameSettings.Instance
    .SetAppCompany("MyStudio")
    .SetAppName("MyGame")
    .SetWindow(1280, 720)
    .Build();

using var game = new MyGame(settings);
game.Run();
```

`SetAppCompany` and `SetAppName` are required.

## Your Game Class

```csharp
using Void.Engine;

public class MyGame : Game
{
    public MyGame(GameSettings settings) : base(settings) { }

    protected override void OnEnter()
    {
        // Load assets and create long-lived systems here.
    }

    protected override void OnUpdate(FrameTime frameTime)
    {
        // Input and game logic.
    }

    protected override void OnDraw(FrameTime frameTime)
    {
        // Rendering.
    }

    protected override void OnExit()
    {
        // Dispose your game-owned resources.
    }
}
```

See [Game Class](Game-Class) for the lifecycle in more detail.

## Content Folder

By default, VOID uses `Content` as the asset root.

Typical layout:

```text
MyGame/
├── Content/
│   ├── Graphics/
│   ├── Audio/
│   ├── Fonts/
│   ├── Levels/
│   └── Shaders/
├── Program.cs
└── MyGame.cs
```

Use `SetContentRoot(...)` if you want a different content directory:

```csharp
var settings = GameSettings.Instance
    .SetAppCompany("MyStudio")
    .SetAppName("MyGame")
    .SetContentRoot("Assets")
    .Build();
```

The directory must exist when the setting is applied.

## The Default Renderer

If you do nothing, VOID creates its built-in OpenGL renderer.

You can request a different OpenGL context version if needed:

```csharp
var settings = GameSettings.Instance
    .SetAppCompany("MyStudio")
    .SetAppName("MyGame")
    .SetOpenGLVersion(3, 3)
    .Build();
```

The built-in default is OpenGL 3.3 Core.

If you are writing a different backend, use [Custom Renderers](Custom-Renderers).

## Internal Resolution vs Window Resolution

`SetWindow` controls the native window size.

`SetViewport` controls the internal render resolution.

For a pixel-art game:

```csharp
var settings = GameSettings.Instance
    .SetWindow(1280, 720)
    .SetViewport(320, 180)
    .SetWindowScaleMode(WindowScaleMode.PixelPerfect)
    .Build();
```

See [Window & Displays](Window-and-Displays) for scaling, displays, fullscreen, and runtime window changes.

## Application Data

VOID creates folders for logs, saves, configuration, and temporary data.

Use:

```csharp
GameSettings.Instance.SetUseApplicationData(true);
```

to use the platform application-data location. Otherwise VOID uses a local application folder.

At runtime you can access:

```csharp
Game.Instance.ApplicationFolder;
Game.Instance.ApplicationLogFolder;
Game.Instance.ApplicationSaveFolder;
Game.Instance.ApplicationConfigFolder;
Game.Instance.ApplicationTempFolder;
```

## Loading Your First Texture

```csharp
private Texture _texture;
private SpriteBatcher _batcher;

protected override void OnEnter()
{
    _texture = AssetManager.Instance.Load<Texture>("Graphics/player.png");
    _batcher = new SpriteBatcher();
}

protected override void OnDraw(FrameTime frameTime)
{
    _batcher.Begin();
    _batcher.Draw(_texture, new Vect2(100, 100), Color.White);
    _batcher.End();
}

protected override void OnExit()
{
    _batcher?.Dispose();
}
```

Textures loaded through `AssetManager` can use VOID's automatic texture atlas.

See [Rendering](Rendering) and [Asset Management](Asset-Management) next.

## Examples

The repository contains complete examples:

- **FlappyBirb**
- **Scavengers**

[Browse the examples on GitHub](https://github.com/Shmellyorc/Void/tree/master/Examples).

---

[Back to Home](Home)
