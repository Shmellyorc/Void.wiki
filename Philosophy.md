## The Problem With Big Engines

Engines like Unity and Unreal try to do everything. They give you physics, networking, UI, animation, visual scripting, and everything else you can think of.

**The problem is your game is unique.**

Take physics. A 2D platformer needs simple collision detection and gravity. A racing game needs vehicle physics with traction, weight transfer, and suspension. A puzzle game might need no physics at all. Yet Unity and Unreal force their physics systems on you whether you need them or not. You can't strip out what you don't need. You can't replace it with something better suited for your game.

UI is the same story. Unity uses UGUI. Unreal uses UMG. You use what they give you or you fight the system to build something custom. This is why many Unity games use third-party UI solutions like Noesis or Coherent. They are fighting the built-in system because it doesn't fit their needs.

Rendering follows the same pattern. Unity's built-in render pipeline was slow and inflexible for years. They eventually created Scriptable Render Pipelines (URP and HDRP) to fix this. But these came years late, and many developers had already built workarounds or switched to other engines. Unreal's rendering is powerful but famously complex. Want to understand how it works? You'll need to read through hundreds of thousands of lines of C++ code. Want to change something? Good luck.

Networking? Unity has UNET (deprecated), then Mirror, then Netcode for GameObjects. Unreal has its own replication system. Each one forces a specific architecture on your game. Want to use a different networking library? You're fighting the engine.

Animation systems are no different. Unity has Mecanim. Unreal has Animation Blueprints. Both are powerful. Both are also rigid. Want to implement a custom animation system? You're fighting the engine.

And asset pipelines? Unity has AssetBundles and Addressables. Unreal has PAK files. Both are complex. Both have quirks. Both leave your assets exposed to extraction tools. Want to encrypt your assets? You're fighting the engine.

**This is the hidden cost of big engines.** You don't just pay with money. You pay with time fighting the engine. You pay with performance carrying systems you don't need. You pay with frustration when something doesn't work the way you expect.

You pay with the freedom to do things your way.

**You fight the engine instead of making your game.**

---

## The Problem With Bare Frameworks

At the other extreme, frameworks like MonoGame and FNA give you almost nothing. They handle rendering, windowing, and input. That's it.

**The problem is these systems are too basic.** They give you the raw tools but none of the supporting infrastructure that every game needs.

Take rendering. MonoGame and FNA let you draw sprites. That's it. If you want texture atlasing to reduce draw calls and improve performance, you have to build it yourself. You have to write your own packing algorithm, your own atlas management, your own defragmentation system. You have to handle texture page allocation, LRU eviction, and GPU uploads. This is a significant amount of work that every game benefits from. Yet every developer has to rebuild it.

Asset loading is the same story. These frameworks give you file I/O. That's it. If you want automatic asset caching so textures and sounds load faster the second time you use them, you build it yourself. If you want LRU eviction to manage memory, you build it yourself. If you want mount-based virtual file systems so you can load assets from different sources, you build it yourself. If you want encrypted asset packs to protect your work from extraction tools, you build that too. Every game needs these things. Every developer builds them from scratch.

Audio follows the same pattern. They give you the ability to play sounds. That's it. If you want pooling to avoid allocating new objects every time a sound plays, you build it yourself. If you want priority-based voice stealing so important sounds play over ambient ones, you build it yourself. If you want category volumes so you can control music, SFX, and UI sounds separately, you build it yourself. If you want background updates so sounds don't block the main thread, you build it yourself. Every game needs these things. Every developer rebuilds them.

Saving and loading? They give you file streams. That's it. If you want encryption to prevent players from cheating, you build it yourself. If you want versioning so save files from older versions still work, you build it yourself. If you want integrity verification to detect corrupted saves, you build it yourself. If you want atomic writes so a crash doesn't corrupt the save file, you build it yourself. Every game needs saving. Every developer rebuilds the same system.

Pathfinding? Nothing. If you want enemies that can navigate around obstacles, you build it yourself. You write your own A* implementation, your own node graph, your own heuristic functions. A* is a solved problem. It has been implemented thousands of times. Why do it again?

Coroutines? Nothing. If you want to write code that runs over multiple frames, you build it yourself. You write your own coroutine manager, your own yield instructions, your own wait system. Every game needs timers, animations, and sequences. Every developer writes the same coroutine system.

Logging? They give you `Console.WriteLine`. That's it. If you want log levels so you can filter messages by severity, you build it yourself. If you want categories so you can see which system logged the message, you build it yourself. If you want file rotation so logs don't fill up the disk, you build it yourself. If you want async writing so logging doesn't block the game, you build it yourself. Every game needs logging. Every developer builds the same logger.

The same goes for input handling beyond the basics, state machines, animation systems, UI frameworks, and dozens of other systems. These are all solved problems. They have been solved thousands of times by thousands of developers. Yet bare frameworks force you to solve them again. Every project. Every time.

**This is the hidden cost of bare frameworks.** You spend your time rebuilding the same systems over and over instead of making your game. You waste time reinventing wheels. You delay shipping your game because you're still writing code that has already been written a thousand times before.

**You build infrastructure instead of making your game.**

---

## The Void Solution

Void sits in the middle.

It gives you the essential building blocks every game needs: rendering, assets, input, audio, saving, pathfinding, coroutines, and logging. **It then gets out of your way.**

Unlike big engines, Void doesn't force you into rigid systems. You aren't locked into a specific physics engine or UI framework. You bring what you need and leave what you don't.

Unlike bare frameworks, Void doesn't make you rebuild solved problems. The essentials are already there, tested and working. You can focus on what makes your game unique instead of writing an audio system from scratch.

**You get rendering.** Not just drawing sprites, but efficient batch rendering with automatic texture atlasing, shader support, and post-processing effects. You can draw thousands of sprites with minimal draw calls. You can apply bloom, blur, and color grading to your entire scene.

**You get assets.** Not just file loading, but automatic caching, LRU eviction, and mount-based virtual file systems. You can load assets from disk, from encrypted packs, or from custom sources. You never load the same asset twice. You never worry about memory bloat.

**You get input.** Not just reading keys and buttons, but action-based input that separates what the player does from how they do it. You define actions like "Jump" and "MoveLeft" and bind them to keyboard keys, mouse buttons, and gamepad buttons. The player can remap controls easily. Your code stays clean and readable.

**You get audio.** Not just playing sounds, but pooled sound instances, priority-based voice stealing, category volumes, and background updates. You can play hundreds of sounds without allocating new objects. You can control music, SFX, and UI sounds separately. You never block the main thread with audio processing.

**You get saving.** Not just writing files, but encrypted save data with manifest verification, version checking, and atomic writes. Players can't cheat by editing save files. Corrupted saves are detected. Save files from older versions are handled gracefully.

**You get pathfinding.** Not just a blank slate, but A*, Dijkstra, BFS, and Greedy algorithms with multiple heuristic functions and diagonal movement modes. You also get flow fields for hundreds of agents moving toward the same target. Your enemies can navigate your levels without you writing a single line of pathfinding code.

**You get coroutines.** Not just timers, but a complete coroutine system with tweens, sequences, concurrent execution, and conditional waits. You can write animations that run over time. You can sequence actions one after another. You can wait for conditions to become true. Your code stays clean and readable.

**You get logging.** Not just `Console.WriteLine`, but asynchronous multi-sink logging with log levels, categories, file rotation, and colored console output. You can log to files, to the console, or to custom sinks. You never block the game with logging. You can filter messages by severity. You can categorize logs by system.

**And you get all of this without the bloat. Without the rigid systems. Without the forced architectures. Without the hidden costs.**

You get the essentials. Then you build the rest.

**You make your game instead of fighting an engine or rebuilding infrastructure.**

---

## The Void Promise

1. **We solve the solved problems** so you don't have to
2. **We never force architecture** on you
3. **We protect your assets** like they're our own
4. **We stay out of your way**

---

## Extensibility Over Lock-In

Void doesn't tell you how to make your game. It gives you the tools and steps aside.

The engine is built around **interfaces and base classes**, not rigid systems. You can swap out any part without fighting the framework. This keeps your code clean, your options open, and your game your own.

Every major system in Void exposes an interface:
- Want a different texture packing algorithm? Implement `IAtlasPacker` and plug it in.
- Need assets from a network drive or cloud storage? Implement `IMount` and add it to the system.
- Want logs sent to a database instead of a file? Implement `ILogSink` and register it.
- Need to save custom data types? Inherit from `ContentTypeWriterReader` and the save system handles the rest.

**You don't modify the engine code. You don't fork the repository. You just implement the interface and register it. The engine finds it and uses it.**

---

## Why Asset Protection Matters

When you release a game, your assets are your intellectual property. Art, music, levels, dialogue. These represent money, time, and creative work.

**Here is how the problem works in practice:**

1. Someone buys your game on a platform like Steam or Itch.io
2. They use readily available extraction tools to open your asset files
3. They pull out every image, sound file, and level
4. They list your entire asset library on asset stores as "Royalty Free" or "Commercial Use"
5. Other developers buy these assets thinking they are legitimate
6. Those developers use your assets in their own games and release them
7. You discover your work being sold and used without your permission
8. Those developers get DMCA takedown notices because they unknowingly used stolen work
9. **Everyone loses time, money, and reputation**

This is not hypothetical. It happens constantly. Most engines leave your assets exposed by default. Unity asset bundles can be opened with free tools. Unreal PAK files are well documented. MonoGame and FNA leave everything as loose files on disk.

**Void takes a different approach. Asset protection is built into the foundation.**

Assets are packed into encrypted, tamper-proof archives using **AES-GCM 256-bit encryption**. The same standard used by governments and militaries. Without the key, the pack is just random bytes. Extraction tools do not work. **Your work stays yours.**

---

## Who Void Is For

| Who | Why Void |
|-----|----------|
| **Indie developers** | A lightweight foundation that gives you the essentials without rebuilding everything from scratch |
| **Small teams** | Asset protection built in so your work stays yours |
| **Anyone tired of fighting their engine** | Void gets out of your way. You build your game your way |
| **AAA studios** | A low-level, customizable framework without the bloat of monolithic engines |
| **Mod developers** | Mount-based virtual file system makes modding straightforward |

Void is lightweight enough for small projects and robust enough for large-scale development. The extensibility and asset protection systems scale to any size team or project.

---

## Stop Fighting. Start Making.

Stop fighting your engine.
Stop rebuilding solved problems.
Start making your game.

Void is free. MIT licensed. Open source.

```
dotnet add package Void.Engine
```