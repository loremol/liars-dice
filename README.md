# Liar's Dice

A small desktop calculator for Liar's Dice. It shows how likely every bid is to be true, which raises are safe, and whether calling liar is worth it.

Builds for Windows, macOS and Linux are on the [releases page](https://github.com/loremol/liars-dice/releases/latest).

<img src="docs/images/main-window.png" width="618">

## Usage

1. Untick *Simple mode*, then set how many dice you have and the face of each.
2. Set how many dice are hidden under the other players' cups.
3. Enter the previous bid, or tick *I'm opening the round*.

Hover over a cell to see the exact odds for that bid.

<img src="docs/images/cell-tooltip.png" width="345">

*Simple mode* (the default) skips your own dice and shows a single "any face" column. Count your matching dice first, then read each quantity as what the hidden dice still have to supply.

<img src="docs/images/simple-mode.png" width="618">

## Building

You need CMake 3.25+ and a C++20 compiler with `std::format` (GCC 13+, Clang 17+ or MSVC 2022). On Linux you also need GLFW's dependencies:

```bash
sudo apt-get install libwayland-dev libxkbcommon-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libgl-dev pkg-config
```

Then:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
ctest --test-dir build --build-config Release --output-on-failure
```

## Credits

Uses [Dear ImGui](https://github.com/ocornut/imgui), [GLFW](https://www.glfw.org/) and [GoogleTest](https://github.com/google/googletest). The font is Droid Sans by Steve Matteson, under the [Apache License 2.0](ui/assets/fonts/LICENSE.txt).
