# Huge-RT

Huge-RT is a small interactive ray tracer written in C. It parses `.rt` scene descriptions, traces rays through a 3D world, and displays the rendered image in a [MiniLibX](https://github.com/42paris/minilibx-linux) window. The project explores the core ideas behind ray tracing, with bonus support for UV-mapped XPM textures and soft shadows.

Inspired by [_The Ray Tracer Challenge_](https://pragprog.com/titles/jbtracer/the-ray-tracer-challenge/) by Jamis Buck.

## Features

- Ray intersections with **spheres, planes, cylinders, cones, and cubes**.
- Phong-style lighting, ambient illumination, multiple point lights, and hard shadows.
- Area-light sampling for soft shadows.
- UV texture mapping using XPM images, including cube-face texture sets.
- Surface patterns: stripes, gradients, rings, checkers, UV checkers, and cube-face color patterns.
- Object transforms and optional material presets (glass and metal).
- Camera setup and `.rt` scene-file parsing.
- Interactive display through MiniLibX.

## Not implemented

**Triangles and triangle optimizations are not implemented.**

## Screenshots

![Beach scene](images_readme/beach.png)

![Chapel scene](images_readme/chapel.png)

![Book cover render](images_readme/book_cover.png)

## Build and run

### Requirements

- A C compiler and `make`.
- The included `libft` and MiniLibX sources/libraries.
- A graphical display. On Linux, the MiniLibX build links against X11 and Xext; install your distribution's X11 development headers and libraries if they are not already available. On macOS, the Makefile selects the included OpenGL MiniLibX and links the AppKit/OpenGL frameworks.

Build from the repository root:

```sh
make
./hugeRT worlds/1_simple_sphere.rt
```

The program accepts one `.rt` scene path and opens a render window. Rendering progress is printed in the terminal; close the window using its window controls (or the configured MiniLibX exit key).

### Make targets

| Target              | Description                                                              |
| ------------------- | ------------------------------------------------------------------------ |
| `make` / `make all` | Build `hugeRT` (the default target).                                     |
| `make test`         | Build the program if needed and run `unit_tests/tests.sh`.               |
| `make clean`        | Remove compiled project object files.                                    |
| `make fclean`       | Run `clean` and remove `hugeRT` and `debugRT`.                           |
| `make re`           | Clean fully and rebuild.                                                 |
| `make debug`        | Build and launch the debug executable (`gdb` on Linux, `lldb` on macOS). |
| `make leak`         | Run the normal executable under Valgrind with `worlds/invalid.rt`.       |
| `make vgdb`         | Run the debug executable under Valgrind's GDB integration.               |
| `make help`         | Print the Makefile's brief target summary.                               |

The Makefile also defines library maintenance targets (`libft`, `minilibx`, `libclean`, `libre`, `ffclean`, and `fre`) and an `lsp` target that generates a compilation database using `bear`.

## Scene files (`.rt`)

A scene is a line-oriented text file. Vectors and colors are comma-separated triples with no spaces inside the triple (for example, `1,0,-3` or `255,128,0`). Blank lines and lines beginning with `#` are accepted. The parser recognizes these principal record identifiers:

| Identifier | Meaning       | Format                                                 |
| ---------- | ------------- | ------------------------------------------------------ |
| `A`        | Ambient light | `A <ratio> <R,G,B>`                                    |
| `C`        | Camera        | `C <position> <orientation> <field-of-view-degrees>`   |
| `L`        | Light         | `L <position> <brightness> <R,G,B> [samples]`          |
| `sp`       | Sphere        | `sp <center> <diameter> <R,G,B>`                       |
| `pl`       | Plane         | `pl <point> <normal> <R,G,B>`                          |
| `cy`       | Cylinder      | `cy <position> <axis> <scale-vector> <height> <R,G,B>` |
| `co`       | Cone          | `co <position> <axis> <diameter> <height> <R,G,B>`     |
| `cu`       | Cube          | `cu <position> <orientation> <size-vector> <R,G,B>`    |

`<position>`, `<center>`, `<point>`, `<normal>`, `<orientation>`, `<axis>`, `<scale-vector>`, and `<size-vector>` are three-component vectors. Colors use integer-like RGB channel values from 0 to 255. The ambient ratio and light brightness are in the range 0 to 1; camera field of view is in degrees. Camera orientation is a direction vector. The light record can include an optional trailing sample value used when constructing the area light; omit it to use the default sampling setup.

Object records may be followed by optional settings, as seen in the example worlds. The parser supports forms including `rota(axis, degrees)`, `pat(pattern, ...)`, `mat(preset)`, `tex(texture_name)`, `scale_tex(x, y, z)`, and `NO SHADOW`. Texture names resolve relative to `texture_files/` and use the `.xpm` extension; cubes use a directory of six face textures under `texture_files/cube/`.

For example, a minimal scene can be written as:

```text
# camera position, forward direction, field of view
C 0,0,-5 0,0,1 70
A 0.2 50,50,50
L 10,10,-20 1 255,255,255

# sphere center, diameter, RGB color
sp 0,0,0 2 255,0,0
```

Scene validation requires at least one light and one object. See the committed `.rt` files for additional combinations and optional object properties.

## Example scenes

The `worlds/` directory includes a range of scenes:

- `worlds/1_simple_sphere.rt` — a simple textured sphere.
- `worlds/2_sp+planes.rt` — spheres and planes, including a material preset.
- `worlds/world_multi_spot.rt` — a scene with multiple lights.
- `worlds/artist.rt` — texture, pattern, transform, and material examples.
- `worlds/cube.rt`, `worlds/beach.rt`, and `worlds/chapel.rt` — cube and cube-map texture examples.

Try one with:

```sh
./hugeRT worlds/artist.rt
```

## Project structure

```text
.
├── Makefile
├── include/
│   ├── miniRT.h
│   └── prototypes_miniRT.h
├── libs/
│   ├── libft/
│   ├── minilibx_linux/
│   └── minilibx_opengl/
├── misc/
│   └── unit_tests/
│       ├── features/
│       ├── requirements.txt
│       └── tests.sh
├── src/
│   ├── 0_main.c
│   ├── 1_parsing/
│   │   ├── 1_count_and_check/
│   │   ├── 2_parse_and_alloc/
│   │   │   ├── 2_parse_objects/
│   │   │   └── 3_parse_optionals/
│   │   └── 3_parsing_utils/
│   ├── 2_objects/
│   │   ├── 1_materials/
│   │   ├── 2_patterns/
│   │   └── 3_textures/
│   ├── 3_ray_tracing/
│   │   ├── calc_colors/
│   │   ├── intersections/
│   │   └── normal_vectors/
│   ├── 8_math/
│   │   ├── matrices/
│   │   └── tuples/
│   └── 9_utils/
├── texture_files/
│   ├── *.xpm
│   └── cube/{beach,chapel,wood}/
├── unit_tests/
└── worlds/
    └── *.rt
```

- **`src/1_parsing/`** validates and parses scene files.
- **`src/2_objects/`** contains object, material, pattern, and texture code.
- **`src/3_ray_tracing/`** handles camera rays, intersections, normals, and lighting.
- **`src/8_math/`** provides tuple and matrix operations.
- **`include/miniRT.h`** and **`include/prototypes_miniRT.h`** are the project headers.
- **`worlds/`** contains sample scenes; **`texture_files/`** holds their XPM assets.
- **`misc/unit_tests/`** contains feature-oriented tests and their runner. `unit_tests/` also holds support/test-library files.

## Screenshots

No rendered screenshot files are currently included in the repository. Add render images here when available.

## Credits

- **Jamis Buck** — _The Ray Tracer Challenge_, the project's ray-tracing inspiration.
- **Aurelien Focant** — My mate for the project.
- **MiniLibX** — windowing and image display; the Linux and OpenGL variants are included under `libs/`.
- **libft** — utility library included under `libs/libft/`.
- **IA** — No IA was use, for asking or generates code, only help to do the README years after cause i was lazy.
