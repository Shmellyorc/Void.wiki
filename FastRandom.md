`FastRandom` is VOID's Xorshift128 pseudo-random number generator. `FastRandom.Shared` gives each thread its own generator, avoiding synchronization between threads. Explicit instances are useful when you need a deterministic seeded sequence.

---

## Overview

| Feature | Description |
|---------|-------------|
| **Algorithm** | Xorshift128 |
| **Shared usage** | One generator per thread through `Shared` |
| **Synchronization** | `Shared` avoids cross-thread contention; explicit instances are not synchronized |
| **Deterministic** | Seeded instances produce reproducible sequences |
| **Distribution** | Uniform distribution for all methods |

---

## Properties

| Property | Description |
|----------|-------------|
| `Shared` | Gets a thread-local `FastRandom` instance for the current thread |

---

## Constructors

```csharp
// Create with a seed for deterministic sequences
var random = new FastRandom(12345);
int value = random.Next(); // Always produces the same sequence

// Create with a seed derived from system time (default)
var random2 = new FastRandom();

// Use the shared thread-local instance
var shared = FastRandom.Shared;
```

---

## Range Semantics

VOID deliberately uses two range conventions:

| Family | Minimum | Maximum |
|---|---|---|
| `Next*` | Inclusive | Exclusive |
| `Range*` | Inclusive | Inclusive |

Examples:

```csharp
int a = random.Next(0, 5);     // 0..4
int b = random.RangeInt(0, 5); // 0..5
```

Equal integer bounds are valid:

```csharp
random.Next(5, 5);     // 5
random.RangeInt(5, 5); // 5
```

Invalid reversed ranges throw `ArgumentOutOfRangeException`. Single-maximum `Next` overloads reject negative maxima while allowing zero.

---

## Methods

### Next

Generates a random non-negative integer.

```csharp
var random = FastRandom.Shared;

// Random integer between 0 and int.MaxValue - 1
int value = random.Next();
```

### Next(maxValue)

Generates a random integer between 0 (inclusive) and the specified maximum (exclusive).

```csharp
// Random integer between 0 and 99
int value = random.Next(100);
```

### Next(minValue, maxValue)

Generates a random integer between the specified minimum (inclusive) and maximum (exclusive).

```csharp
// Random integer between 10 and 99
int value = random.Next(10, 100);
```

### NextBoolean

Generates a random boolean value.

```csharp
bool value = random.NextBoolean();  // true or false
```

### NextFloat

Generates a random float between 0 (inclusive) and 1 (exclusive).

```csharp
float value = random.NextFloat();  // 0.0 to 1.0
```

### NextFloat(maxValue)

Generates a random float between 0 (inclusive) and the specified maximum (exclusive).

```csharp
float value = random.NextFloat(100f);  // 0.0 to 100.0
```

### NextFloat(minValue, maxValue)

Generates a random float between the specified minimum (inclusive) and maximum (exclusive).

```csharp
float value = random.NextFloat(10f, 100f);
```

### NextDouble

Generates a random double between 0 (inclusive) and 1 (exclusive).

```csharp
double value = random.NextDouble();  // 0.0 to 1.0
```

### NextDouble(maxValue)

Generates a random double between 0 (inclusive) and the specified maximum (exclusive).

```csharp
double value = random.NextDouble(100.0);
```

### NextDouble(minValue, maxValue)

Generates a random double between the specified minimum (inclusive) and maximum (exclusive).

```csharp
double value = random.NextDouble(10.0, 100.0);
```

### RangeInt

Generates a random integer between the specified minimum (inclusive) and maximum (inclusive).

```csharp
// Random integer between 10 and 100 inclusive
int value = random.RangeInt(10, 100);
```

### RangeFloat

Generates a random float between the specified minimum (inclusive) and maximum (inclusive).

```csharp
float value = random.RangeFloat(10f, 100f);
```

### RangeDouble

Generates a random double between the specified minimum (inclusive) and maximum (inclusive).

```csharp
double value = random.RangeDouble(10.0, 100.0);
```

---

## Examples

### Basic Usage

```csharp
var random = FastRandom.Shared;

int diceRoll = random.RangeInt(1, 6);
float health = random.NextFloat(50f, 100f);
bool criticalHit = random.NextBoolean();
```

### Deterministic Sequences

```csharp
// Seeded random for reproducible results
var random1 = new FastRandom(42);
var random2 = new FastRandom(42);

int a = random1.Next();  // Same value
int b = random2.Next();  // Same value

// Useful for testing and procedural generation
```

### Thread-Local Shared Usage

```csharp
Parallel.For(0, 100, i =>
{
    // Each worker thread gets its own Shared instance.
    int value =
        FastRandom.Shared.Next(100);
});
```

Do not share one explicitly created `FastRandom` instance across threads unless your own code synchronizes access.

---

## Performance

| Method | Performance |
|--------|-------------|
| `Next()` | Fast |
| `Next(max)` | Fast |
| `NextFloat()` | Fast |
| `NextDouble()` | Fast |
| `NextBoolean()` | Fast |

FastRandom is significantly faster than `System.Random` and uses no locks when accessed through the `Shared` property.

---

## Summary

| Feature | Support |
|---------|---------|
| Xorshift128 algorithm | ✅ |
| Thread-local instances | ✅ |
| Deterministic seeding | ✅ |
| Integer generation | ✅ |
| Float generation | ✅ |
| Double generation | ✅ |
| Boolean generation | ✅ |
| Inclusive ranges | ✅ |
| Exclusive ranges | ✅ |

---

**[Back to Math Library](Math-Library)**