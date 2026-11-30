---
title: Kuru
date: 2026-11-30
---

[Kuru](https://github.com/woshiwuja/kuru) is my current WIP Vulkan Engine.

It was born due to the necessity of an engine capable of handling
thousands of NPCs over a large map (like Dwarf Fortress).

It's mostly a bunch of third party libraries mixed and matched together at the moment.

Current features: 

- Plugin System
- FMOD audio (idk about this, i don't like the licensing)
- Jolt Physics
- PBR rendering and lights
- Parallax mapping for lightweight but 3D looking structures. 
- Save Load mechanism
- ImGui editors for most of the components (yes ECS, yes)
- YarnSpinner for node based conversations. This was made by Claude to be fair since i didnt care much. It started from the YarnCPP library for Unreal and adapted it.
- Hair System (not working too well, really heavy and i kinda dropped it (from Jolt))
for more info you can look here [HAIR](https://www.cemyuksel.com/research/hairmodels/)
- Editor. Which is basically an in game editor but whatever
- Tracy Integration for performance analysis

Lacking: 

- Particles. I haven't wrapped my head around it.
- Scripting. I want a scripting language since making every plugin in C++ is becoming more difficult (see point after)
- DLL loading. Plugins are currently built inside the game but i want them to be hot-reloadable.
- InGame - System editor. I dont really know what i want from this.
- Wiki, Docs / etc. I dont want to write since nobody is gonna read it
- InEditor - Texture Editor. I kinda want a brush like system to paint bump mapping and such while inside the game. It shouldnt be too hard
The engine can already be used to make actual games but atm it has not done that. Because i like engines more than games 
 

