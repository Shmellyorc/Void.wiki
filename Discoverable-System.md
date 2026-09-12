# Discoverable System

`DiscoverableHelper` finds classes that opt into reflection-based discovery with `[Discoverable]`.

It is useful for:

- gameplay registries
- factories
- item/spell/quest discovery
- editor/debug tools
- services
- plugin systems you build
- dynamically loaded assemblies

The helper discovers **types that are already loaded into the process**. It is not, by itself, a DLL loader or complete mod manager.

## Basic Pattern

Define an interface for your own system:

```csharp
public interface IItemDefinition
{
    void Register();
}
```

Mark implementations:

```csharp
[Discoverable(
    Name = "HealthPotion",
    Category = "Potion",
    Priority = 10)]
public sealed class HealthPotionDefinition
    : IItemDefinition
{
    public void Register()
    {
    }
}
```

Find them:

```csharp
IReadOnlyList<Type> itemTypes =
    DiscoverableHelper.FindAll<IItemDefinition>();
```

Results are ordered by `Priority`, lower numbers first.

## DiscoverableAttribute

Useful properties:

| Property | Purpose |
|---|---|
| `Name` | Identifier for the type |
| `Category` | Grouping |
| `Priority` | Sort order; lower comes first |
| `Enabled` | Exclude a type from results without removing the attribute |
| `Metadata` | Developer-defined extra data |

`Name` and `Category` can be strings or enums.

Example:

```csharp
public enum PotionName
{
    Health,
    Mana
}

public enum ContentCategory
{
    Potion,
    Weapon
}

[Discoverable(
    Name = PotionName.Health,
    Category = ContentCategory.Potion)]
public sealed class HealthPotion : IItemDefinition
{
    public void Register() { }
}
```

## Find by Name

```csharp
Type type =
    DiscoverableHelper.FindSingleByName<IItemDefinition>(
        "HealthPotion");
```

If there is not exactly one match, `FindSingle...` returns `null`.

For multiple matches:

```csharp
IReadOnlyList<Type> types =
    DiscoverableHelper.FindManyByName<IItemDefinition>(
        "HealthPotion");
```

## Find by Category

```csharp
IReadOnlyList<Type> potions =
    DiscoverableHelper.FindManyByCategory<IItemDefinition>(
        "Potion");
```

## Find by Name and Category

```csharp
IReadOnlyList<Type> matches =
    DiscoverableHelper.FindManyByNameAndCategory<IItemDefinition>(
        "HealthPotion",
        "Potion");
```

## Try Methods

If you prefer a boolean:

```csharp
if (DiscoverableHelper.TryFindSingleByName<IItemDefinition>(
        "HealthPotion",
        out Type type))
{
    // Use type.
}
```

There are equivalent `TryFind...` forms for category and name/category searches.

## Instantiate a Discovered Type

Discovery returns `Type` objects. `InstanceHelper` can construct them.

```csharp
Type type =
    DiscoverableHelper.FindSingleByName<IItemDefinition>(
        "HealthPotion");

IItemDefinition item =
    InstanceHelper.CreateInstanceFromType<IItemDefinition>(
        type,
        null);

item?.Register();
```

## Assembly Scan Modes

Configure discovery before `Build()`:

```csharp
var settings = GameSettings.Instance
    .SetDiscoverableScanMode(
        AssemblyScanMode.ExcludeFramework)
    .Build();
```

Modes:

| Mode | Behavior |
|---|---|
| `All` | Scan all loaded assemblies |
| `ExcludeFramework` | Exclude framework and `Void.*` assemblies; default |
| `Whitelist` | Scan only assembly names explicitly added |
| `Blacklist` | Scan all except assembly names explicitly added |
| `Custom` | Use your own assembly predicate |

Whitelist/blacklist assembly names:

```csharp
GameSettings.Instance
    .SetDiscoverableScanMode(
        AssemblyScanMode.Whitelist)
    .AddDiscoverableAssembly(
        "MyGame.Content");
```

Custom filter:

```csharp
GameSettings.Instance
    .SetDiscoverableScanMode(
        AssemblyScanMode.Custom)
    .SetDiscoverableAssemblyFilter(
        assembly =>
            assembly.GetName().Name?.StartsWith(
                "MyGame",
                StringComparison.OrdinalIgnoreCase)
            == true);
```

## Dynamically Loaded Assemblies

`DiscoverableHelper` watches assembly-load changes and refreshes its type scan when needed.

If you have performed unusual runtime loading/unloading work and want to force a rescan:

```csharp
DiscoverableHelper.InvalidateCaches();
```

Remember: VOID does not automatically choose, download, trust, or execute arbitrary plugin DLLs for your game. If you build a code-mod/plugin loader, assembly loading and its security policy belong to that loader.

## LibraryModAttribute

VOID currently includes `[assembly: LibraryMod]` as a marker attribute:

```csharp
[assembly: LibraryMod]
```

It can be useful to a mod/plugin manager **you build** when classifying an assembly.

The core engine does not currently provide a complete `IMod` lifecycle or built-in dependency/mod manager around that marker.

## Metadata

Metadata can hold your own object:

```csharp
public sealed record ContentInfo(
    string Author,
    int Version);

[Discoverable(
    Name = "Weather",
    Category = "Gameplay",
    Metadata = new ContentInfo(
        "MyStudio",
        2))]
public sealed class WeatherDefinition : IItemDefinition
{
    public void Register() { }
}
```

If you have the attribute instance, helper methods such as `MetadataAs<T>()` can safely cast its metadata.

---

[Instance Helper](Instance-Helper) · [Mod Support](Mod-Support) · [Back to Home](Home)
