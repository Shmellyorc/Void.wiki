Void's Beacon system provides a publish/subscribe (pub/sub) system for decoupled communication. Systems can send messages without knowing who is listening, and subscribers can listen for messages without knowing who is sending them.

## The Problem
Without a pub/sub system, code becomes tightly coupled. When a player dies, the player object directly calls methods on the UI, the audio system, and the score system. The player code has to know about every system that cares about player death. Adding new systems means modifying the player code.

```csharp
// Tight coupling
player.OnDeath(() =>
{
    ui.ShowGameOver();
    audio.PlayDeathSound();
    score.Reset();
    // Every new system requires modifying this code
});
```

## The Solution
With beacons, the player just says "PlayerDied" and anyone who cares can react. The player doesn't know or care who is listening.

```csharp
// Loose coupling
BeaconManager.Instance.Publish("PlayerDied", playerPosition, playerHealth);

// UI reacts
BeaconManager.Instance.Subscribe("PlayerDied", handle =>
{
    var pos = handle.Get<Vect2>(0);
    ui.ShowGameOver(pos);
});

// Audio reacts
BeaconManager.Instance.Subscribe("PlayerDied", handle =>
{
    audio.PlayDeathSound();
});

// Score reacts
BeaconManager.Instance.Subscribe("PlayerDied", handle =>
{
    score.Reset();
});
```

## Basic Usage
**Subscribe to a topic**
```csharp
BeaconManager.Instance.Subscribe("PlayerDied", handle =>
{
    Console.WriteLine($"Player died!");
});
```

**Subscribe with an enum**
```csharp
public enum GameBeacons { PlayerDied, LevelStarted, GameOver }

BeaconManager.Instance.Subscribe(GameBeacons.PlayerDied, handle =>
{
    Console.WriteLine("Player died!");
});
```

**Timed subscription**
```csharp
BeaconManager.Instance.Subscribe(
    GameBeacons.PlayerDied,
    OnPlayerDied,
    5f);
```

The handler is active immediately and may run multiple times during those five seconds. Timed subscriptions use `Game.Instance.FrameTime.TotalTime` and clean themselves up lazily when the topic is next touched.

**Subscribe once**
```csharp
BeaconManager.Instance.SubscribeOnce(
    GameBeacons.PlayerDied,
    OnPlayerDied);
```

`SubscribeOnce` automatically removes itself before invoking the real handler, so it runs at most once.

A one-shot subscription can also expire if the event never arrives:

```csharp
BeaconManager.Instance.SubscribeOnce(
    GameBeacons.PlayerDied,
    OnPlayerDied,
    TimeSpan.FromSeconds(5));
```

See [BeaconManager Extensions](Beacon-Manager-Extensions) for `TimeSpan`, one-shot, timed one-shot, and delayed-publish helpers.

**Publish a beacon**
```csharp
BeaconManager.Instance.Publish("PlayerDied");
```

**Publish with data**
```csharp
BeaconManager.Instance.Publish("PlayerDied", playerPosition, playerHealth, playerName);
```

**Publish after a delay**
```csharp
var pending = BeaconManager.Instance.PublishDelay(
    GameBeacons.PlayerDied,
    2f,
    playerPosition,
    playerHealth);
```

`PublishDelay` uses scaled coroutine time and returns a `CoroutineHandle`, so the pending publish can be cancelled with `pending.Stop()`. The core `BeaconManager.Publish` path remains synchronous.

## Accessing Data
Beacons can carry data payloads. `BeaconHandle` is a `readonly struct`, and its `Data` property exposes a read-only view of the payload. `Count` reports the number of payload items.

Access payloads by index:

```csharp
BeaconManager.Instance.Subscribe("PlayerDied", handle =>
{
    var position = handle.Get<Vect2>(0);
    var health = handle.Get<float>(1);
    var name = handle.Get<string>(2);
});
```

**TryGet for safe access**
```csharp
if (handle.TryGet<Player>(0, out var player))
{
    // player is valid and can be used safely
}
```

For common positional payloads, extension overloads can read up to five typed values directly:

```csharp
if (handle.TryGet<Vect2, int, string>(
    out var position,
    out var score,
    out var reason))
{
    // all three values matched
}
```

Other helpers include `Get<T>()`, `GetOr(...)`, `Has<T>()`, `IsTopic(...)`, `HasData()`, and `IsEmpty()`.

See [BeaconHandle Extensions](Beacon-Handle-Extensions) for the full typed payload helper set.

## Unsubscribing

Permanent subscriptions stay active until they are removed. Store the handler reference and unsubscribe when no longer needed:

```csharp
Action<BeaconHandle> handler = handle =>
{
    Console.WriteLine("Received beacon!");
};

BeaconManager.Instance.Subscribe("PlayerDied", handler);

// Later, unsubscribe
BeaconManager.Instance.Unsubscribe("PlayerDied", handler);
```

## Clearing All Subscriptions
```csharp
BeaconManager.Instance.Clear();
```

## Performance
The Beacon system keeps the publish path small:

- Topics are hashed using FNV-1a for fast lookups.
- Topics are stored in a concurrent dictionary.
- Subscribers for a topic are combined into one multicast `Action<BeaconHandle>`.
- `Publish` performs the topic lookup and invokes that multicast action directly. It does not manually loop over subscribers.
- Subscription mutations are synchronized separately, so normal publishing does not take the subscription lock.
- Timed subscriptions use absolute `FrameTime.TotalTime` values instead of a per-frame Beacon update.
- Expired timed subscriptions are cleaned up only for the topic being touched.
- One-shot subscriptions self-remove before invoking the real callback.

## When to Use Beacons
Use beacons for cross-system communication where the sender doesn't need to know who is listening:
- Player events (death, level up, damage)
- Game state changes (started, paused, game over)
- UI events (menu opened, button clicked)
- System events (asset loaded, save started)
- Custom events (quest completed, achievement unlocked)

Don't use beacons for:
- Performance-critical code paths (each publish has overhead)
- Direct one-to-one communication (use direct method calls)
- Situations where you need a return value (beacons are one-way)

## Topics vs Enums
Use strings for dynamic topics:
```csharp
BeaconManager.Instance.Publish($"LevelCompleted_{levelId}");
```

Use enums for fixed topics:
```csharp
public enum GameBeacons { PlayerDied, LevelStarted, GameOver }

BeaconManager.Instance.Publish(GameBeacons.PlayerDied);
```

Enums are type-safe and prevent typos. They are recommended for most use cases.

## Subscription Lifetime

Permanent subscriptions should be removed when their owner is destroyed:

```csharp
public class MySystem : IDisposable
{
    public MySystem()
    {
        BeaconManager.Instance.Subscribe(GameBeacons.PlayerDied, OnPlayerDied);
    }

    public void Dispose()
    {
        BeaconManager.Instance.Unsubscribe(GameBeacons.PlayerDied, OnPlayerDied);
    }

    private void OnPlayerDied(BeaconHandle handle)
    {
        // Handle event
    }
}
```

For temporary listeners, timed subscriptions and `SubscribeOnce` can remove themselves automatically when that lifetime matches the gameplay behavior.

---

## See Also

- [Beacon Manager](Beacon-Manager)
- [BeaconManager Extensions](Beacon-Manager-Extensions)
- [BeaconHandle Extensions](Beacon-Handle-Extensions)
- [Coroutines](Coroutines)

---

[Back to Home](Home)