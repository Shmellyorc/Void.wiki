# Rendering

VOID uses a renderer-neutral batching layer. Normal game code draws with `SpriteBatcher`, `PrimitiveBatcher`, textures, shaders, cameras, and render targets without talking directly to OpenGL or SDL.

The built-in graphics backend uses **Silk.NET.OpenGL**. SDL3 owns the native window/platform layer internally.

If you want to replace the graphics backend itself, see [Custom Renderers](Custom-Renderers).

For reproducible sprite-rendering measurements of the built-in OpenGL path, including a 25,000-sprite comparison with MonoGame, see [Performance Benchmarks](Performance-Benchmarks).

## Built-in OpenGL Renderer

No renderer setup is required for normal use.

```csharp
var settings = GameSettings.Instance
    .SetAppCompany("MyStudio")
    .SetAppName("MyGame")
    .Build();
```

If no custom renderer is registered, VOID creates its built-in OpenGL backend.

The requested OpenGL version can be changed:

```csharp
GameSettings.Instance.SetOpenGLVersion(3, 3);
```

The built-in default is OpenGL 3.3 Core.

## SpriteBatcher

Create a batcher once and reuse it:

```csharp
private SpriteBatcher _batcher;

protected override void OnEnter()
{
    _batcher = new SpriteBatcher();
}
```

Draw inside `OnDraw`:

```csharp
_batcher.Begin(SortMode.BackToFront);

_batcher.Draw(texture, new Vect2(100, 100), Color.White);

_batcher.Draw(
    texture,
    new Rect2(200, 200, 64, 64),
    Color.Red,
    rotation: 0.5f,
    scale: new Vect2(2, 2),
    origin: new Vect2(32, 32),
    effects: TextureEffects.None,
    depth: 0.5f);

_batcher.End();
```

Dispose it when your game exits:

```csharp
protected override void OnExit()
{
    _batcher?.Dispose();
}
```

## Draw vs DrawBypassAtlas

Use normal `Draw` for ordinary texture assets. VOID can pack those into the texture atlas.

```csharp
var player = AssetManager.Instance.Load<Texture>("Graphics/player.png");

_batcher.Begin();
_batcher.Draw(player, position, Color.White);
_batcher.End();
```

Use `DrawBypassAtlas` when the texture should be submitted directly instead of being packed, such as a render-target texture or a runtime/procedural texture:

```csharp
var target = RenderTarget.Get(256, 256);

// ... render into target ...

_batcher.Begin();
_batcher.DrawBypassAtlas(target.GetTexture(), Vect2.Zero, Color.White);
_batcher.End();

RenderTarget.Return(target);
```

## PrimitiveBatcher

`PrimitiveBatcher` is for geometry such as lines, rectangles, circles, and polygons.

```csharp
private PrimitiveBatcher _primitives = new();

protected override void OnDraw(FrameTime frameTime)
{
    _primitives.Begin(SortMode.BackToFront);

    _primitives.DrawRect(
        new Vect2(100, 100),
        new Vect2(200, 150),
        Color.Red);

    _primitives.DrawLine(
        new Vect2(0, 0),
        new Vect2(100, 100),
        Color.Green);

    _primitives.DrawCircleOutline(
        new Vect2(300, 300),
        50,
        Color.Blue,
        32);

    _primitives.End();
}
```

## Scissor Clipping

`SpriteBatcher` and `PrimitiveBatcher` inherit renderer-neutral scissor clipping from `BaseBatcher`. Use it when drawing should be restricted to a rectangular region, such as a scrollable UI panel, inventory window, minimap, or editor view.

```csharp
_batcher.Begin();

_batcher.SetScissor(new Rect2(100, 80, 320, 180));

_batcher.Draw(texture, new Vect2(80, 80), Color.White);
_batcher.Draw(texture, new Vect2(180, 120), Color.White);

_batcher.ClearScissor();

_batcher.Draw(texture, new Vect2(500, 120), Color.White);

_batcher.End();
```

The scissor rectangle uses VOID's logical viewport coordinates with a top-left origin. VOID converts it to the active render target's pixel size before submitting the draw, so the same logical rectangle works with supersampling and custom render targets.

Changing or clearing the scissor while a batch already has queued geometry flushes that geometry first. Earlier draws therefore keep the clip state they were submitted with, while later draws use the new state.

If one clip should apply to the whole batch, it may also be selected before `Begin()`:

```csharp
_batcher.SetScissor(new Rect2(40, 40, 640, 360));

_batcher.Begin();
_batcher.Draw(texture, position, Color.White);
_batcher.End();
```

`End()` performs its final flush and then clears the scissor automatically, so clipping does not leak into the next batch. `ClearScissor()` is only required when you want to return to unclipped drawing before the current batch ends.

Custom renderer backends receive the resolved clip through `RenderCommand.ScissorRectangle`. See [Custom Renderers → Scissor Clipping](Custom-Renderers#scissor-clipping).

## Cameras

Pass a `BaseCamera` to `Begin` when a batch should render in world space:

```csharp
_batcher.Begin(
    SortMode.BackToFront,
    camera: camera);

_batcher.Draw(
    texture,
    worldPosition,
    Color.White);

_batcher.End();
```

The standard `Camera` supports position, zoom, rotation, world bounds, visible bounds, and screen/world conversion.

When a camera is supplied to `Begin(...)`, the batcher updates it automatically before reading its view-projection matrix. If the same camera is used by multiple batchers during one rendered frame, its time-based update runs only once for that frame. Custom cameras can override the protected `OnUpdate(FrameTime)` hook.

`SpriteBatcher` also uses the supplied camera's conservative `ViewBounds` for coarse destination-rectangle culling.

See [Camera](Camera) for camera behavior and [Matrix](Matrix) for the matrix pipeline behind it.

## Texture Atlasing

VOID's atlas manager can combine asset textures into larger pages so many sprites can share GPU texture state.

Typical settings:

```csharp
GameSettings.Instance
    .SetAtlasPageSize(2048)
    .SetAtlasPageCount(4)
    .SetAtlasDefragThreshold(0.30f)
    .SetAtlasDefragMovesPerFrame(10);
```

`SpriteBatcher.Begin()` automatically processes the configured number of pending defrag moves.

If you want to do extra work during a loading screen:

```csharp
AtlasManager.Instance.ProcessPendingDefragMoves(50);
```

See [Atlas Manager](Atlas-Manager) for the packing/defragmentation system.

## Shaders

Shader assets are renderer-neutral at the engine level. The active graphics backend creates the backend program.

Load a shader:

```csharp
var shader = AssetManager.Instance.Load<Shader>("Shaders/glow.shader");
```

Set uniforms:

```csharp
shader.SetUniform("uTime", 1.5f);
shader.SetUniform("uColor", Color.Red);
shader.SetUniform("uProjection", projectionMatrix);
```

Apply it to a batcher:

```csharp
_batcher.SetShader(shader);

_batcher.Begin();
_batcher.Draw(texture, position, Color.White);
_batcher.End();
```

A `.shader` file uses sections:

```text
[language]
glsl

[vertex]
// vertex source

[fragment]
// fragment source
```

If `[language]` is omitted, GLSL is assumed.

VOID's shader language enum also includes HLSL, SPIR-V, DXIL, MSL, and custom representations. Whether a representation works depends on the active renderer backend.

## Render Targets

Use a render target when you want to draw into a texture instead of directly into the main game surface:

```csharp
var target =
    RenderTarget.Get(320, 180);

target.Clear(Color.Transparent);

_batcher.Begin(renderTarget: target);
_batcher.Draw(texture, position, Color.White);
_batcher.End();

target.Display();

Texture result =
    target.GetTexture();
```

Return pooled targets when finished:

```csharp
RenderTarget.Return(target);
```

Render targets participate in the same renderer-neutral batching path as the main game surface.

When drawing a render-target texture later, use `DrawBypassAtlas` so the runtime target is not copied into the texture atlas.

See [Draw vs DrawBypassAtlas](#draw-vs-drawbypassatlas).

## Post-Processing

```csharp
var bloomShader =
    AssetManager.Instance.Load<Shader>("Shaders/bloom.shader");

var postProcessor =
    new PostProcessor(bloomShader, new Vect2(1920, 1080));
```

Apply it:

```csharp
postProcessor.Apply(sceneTarget, camera);

Texture result = postProcessor.GetResultTexture();

_batcher.Begin();
_batcher.DrawBypassAtlas(result, Vect2.Zero, Color.White);
_batcher.End();
```

## Blend Modes

```csharp
_batcher.Begin(blendMode: BlendMode.Alpha);
_batcher.Begin(blendMode: BlendMode.Add);
_batcher.Begin(blendMode: BlendMode.Multiply);
_batcher.Begin(blendMode: BlendMode.None);
```

Custom blend mode:

```csharp
var custom = BlendMode.Create(
    colorSrc: BlendFactor.SrcAlpha,
    colorDst: BlendFactor.One,
    colorEq: BlendEquation.Add,
    alphaSrc: BlendFactor.One,
    alphaDst: BlendFactor.One,
    alphaEq: BlendEquation.Add);
```

## Renderer Boundary

The important architectural split is:

```text
Your game
   ↓
SpriteBatcher / PrimitiveBatcher / Texture / Shader / RenderTarget
   ↓
VOID renderer-neutral graphics contracts
   ↓
Selected renderer backend
   ↓
OpenGL today, or another backend supplied by a plugin
```

Normal game code should stay above that boundary.

---

[Back to Home](Home)
