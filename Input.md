# Input

VOID provides keyboard, mouse, gamepad, and action-based input.

SDL3 is used internally for platform input, but SDL types are not exposed to normal game code.

## Keyboard

Get a snapshot:

```csharp
var state = Keyboard.GetState();
```

Check keys:

```csharp
if (state.IsKeyDown(KeyboardKey.W))
    MoveForward();

if (state.IsKeyUp(KeyboardKey.Escape))
    KeepRunning();
```

Get currently pressed keys:

```csharp
KeyboardKey[] pressed = state.GetPressedKeys();
int count = state.GetPressedKeyCount();
```

`KeyboardState` keeps the existing `CapsLock` and `NumLock` properties for compatibility. The current SDL-backed implementation does not yet report lock-state toggles, so do not build gameplay logic around those two values.

## Mouse

```csharp
var mouse = Mouse.GetState();
```

Buttons:

```csharp
if (mouse.IsButtonPressed(MouseButton.Left))
    SelectObject();

if (mouse.IsButtonReleased(MouseButton.Right))
    CloseMenu();
```

Position:

```csharp
Vect2 position = mouse.Position;
float x = mouse.X;
float y = mouse.Y;
```

Scroll wheel:

```csharp
int wheel = mouse.ScrollWheel;
```

Move the cursor:

```csharp
Mouse.SetPosition(100, 200);
```

## Gamepads

Gamepads are handled through VOID's own API with SDL3 controller/gamepad support underneath.

Get a state:

```csharp
var state = Gamepad.GetState();
```

Buttons:

```csharp
if (state.IsButtonPressed(GamepadButton.A))
    Jump();
```

Sticks and triggers:

```csharp
Vect2 left = state.LeftStick;
Vect2 right = state.RightStick;

float leftTrigger = state.LeftTrigger;
float rightTrigger = state.RightTrigger;
```

Directional force:

```csharp
float horizontal =
    state.GetForce(GamepadButton.LeftStickRight) -
    state.GetForce(GamepadButton.LeftStickLeft);
```

Dead zone:

```csharp
GameSettings.Instance.SetDeadZone(0.20f);
```

Specific player:

```csharp
var playerOne = Gamepad.GetState(PlayerIndex.One);
```

## Input Actions

Actions let game code refer to intent instead of a specific device.

### Define Actions

```csharp
InputAction.AddAction("Jump")
    .AddKey(KeyboardKey.Space)
    .AddKey(KeyboardKey.Up)
    .AddGamepad(GamepadButton.A);

InputAction.AddAction("MoveLeft")
    .AddKey(KeyboardKey.Left)
    .AddKey(KeyboardKey.A)
    .AddGamepad(GamepadButton.DPadLeft)
    .AddGamepad(GamepadButton.LeftStickLeft);
```

Enums are useful for larger games:

```csharp
public enum Actions
{
    Jump,
    MoveLeft,
    MoveRight,
    Pause
}

InputAction.AddAction(Actions.Jump)
    .AddKey(KeyboardKey.Space)
    .AddGamepad(GamepadButton.A);
```

### Read Actions

```csharp
var actions = InputAction.GetState();

if (actions.IsPressed(Actions.Jump))
    Jump();

if (actions.IsHeld(Actions.MoveLeft))
    MoveLeft();

if (actions.IsReleased(Actions.Pause))
    TogglePause();
```

Detailed state:

```csharp
switch (actions.GetState(Actions.Jump))
{
    case ActionState.Pressed:
        break;

    case ActionState.Held:
        break;

    case ActionState.Released:
        break;

    case ActionState.Up:
        break;
}
```

## Ignore Input While Unfocused

VOID can suppress input while its window does not have focus:

```csharp
GameSettings.Instance
    .SetIgnoreInputWhenUnfocused(true);
```

The keyboard backend checks the current VOID window focus state before returning pressed keys.

---

[Back to Home](Home)
