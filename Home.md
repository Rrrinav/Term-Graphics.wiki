# Term Graphics a simple terminal graphics and rendering library

> This is a wiki for my Terminal Graphics library

## Index

[Folder Structure](#folder-structure)
[Renderer Ascii](#renderer-ascii) 

## Folder Structure

```bash
../
├── assets
├── Camera
├── dependencies
├── Engine
├── Examples
├── l_gebra
├── window
├── README.md
├── renderer2D
├── sprite_engine.cpp
├── time
└── Makefile
```
This library has a very simple folder structure

**[assets](https://github.com/Rrrinav/Term-Graphics/tree/main/assets)** folder contains all the assets required in demos and during development & some default assets that you can use during your development too, like some sprites and obj files etc..

**[Camera](https://github.com/Rrrinav/Term-Graphics/tree/main/Camera)** folder a simple 2D camera implementation.

**[dependencies](https://github.com/Rrrinav/Term-Graphics/tree/main/dependencies)** folder contains external (only **[stb_image](https://github.com/nothings/stb) (special thanks to nothings)) & in library implementations of dependencies like color, font, image, gradient, font etc. that you can use without importing them as they're already imported in Ascii class. 

**[Engine](https://github.com/Rrrinav/Term-Graphics/tree/main/Engine)** contains implementation of 3D renderer *Engine3D* and related classes like Mesh and Triangle3D

**[Examples](https://github.com/Rrrinav/Term-Graphics/tree/main/Examples)** contains, well Examples

**[l_gebra](https://github.com/Rrrinav/Utilities)** folder contains l_gebra a linear algebra header only library written by me again

**[time](https://github.com/Rrrinav/Term-Graphics/tree/main/time)** folder contains implementations of utilities that deal with time like Fps engine and all.

**[Window](https://github.com/Rrrinav/Term-Graphics/tree/main/window)** folder contains implementations of window management which mostly deals with i/o, drawing and keyboard and mouse events.

**[renderer2D](https://github.com/Rrrinav/Term-Graphics/tree/main/renderer2D)** contains implementation of 2D renderer ascii and related implementations

## Renderer Ascii

> A simple main interface needed for most graphics and most of the general work 