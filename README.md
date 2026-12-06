# Fractol

![Language: C](https://img.shields.io/badge/language-C-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![42 School](https://img.shields.io/badge/42-school%20project-black)

An interactive fractal explorer written in C with MiniLibX: zoom into the Mandelbrot set and wander through Julia sets in real time.

## About

`fractol` is a 42 school graphics project. It renders the Mandelbrot set and Julia sets into a 1000x1000 window using
the school's MiniLibX (X11) library. Each pixel is mapped to a point of the complex plane, the iteration
`z = z^2 + c` is run, and the pixel is coloured according to how quickly the point escapes.

## Features

- Two fractals: `mandelbrot` and `julia` (the Julia constant is given on the command line).
- Zoom in and out with the mouse wheel, centred on the cursor.
- Move around with the arrow keys or WASD.
- Raise or lower the iteration count (`m` / `n`) for more or less detail.
- Cycle the colour palette with the space bar.
- Julia sets: click with the left or right mouse button to set the constant to the cursor position.
- The colour of a pixel is a blend between black and the current colour based on its escape iteration.

## Tech stack

- C, compiled with `cc -Wall -Wextra -Werror`
- MiniLibX (bundled in `mlx/`, X11 version) and a personal `libft`
- Make

## Build

Requires a Linux system with the X11 development libraries (`-lX11 -lXext`) and `math`.

```sh
git clone https://github.com/batuhankiskac/Fractol.git
cd Fractol
make
```

Makefile targets: `all`, `clean`, `fclean`, `re`, `norm`.

## Usage

```sh
./fractol mandelbrot
./fractol julia <real> <imaginary>
```

Examples:

```sh
./fractol julia -0.4 +0.6
./fractol julia -0.835 -0.2321
```

| Input | Action |
| --- | --- |
| Mouse wheel | zoom in / out |
| Arrow keys or `W` `A` `S` `D` | move |
| `M` / `N` | more / fewer iterations |
| Space | change colour |
| Left / right click (Julia) | change the Julia constant |
| `Esc` or window close button | quit |

Any other arguments print a usage message and exit with an error.

## Project structure

```
fractol.c / fractol.h   entry point and shared types
src/fractol_init.c      MLX window and image setup
src/fractol_render.c    per-pixel iteration and drawing
src/fractol_events.c    keyboard, mouse and close handlers
src/fractol_color.c     colour blending and palette
src/fractol_utils_*.c   complex math, number parsing, help text
libft/  mlx/            support libraries
```

## License

Released under the [MIT License](LICENSE). The bundled `mlx/` library keeps its own license (see `mlx/LICENSE`).
