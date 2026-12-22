# GRIDLOCK '02 (Linux)

New York City, fall 2002. Skate through Hell’s Kitchen, take a cab through Midtown, or cross the bridge into New Jersey. There are twelve jobs to play through and a whole city to explore between them.

<p align="center">
  <a href="hells-kitchen.jpg"><img src="hells-kitchen.jpg" width="49%" alt="Skating toward a block party in Hell’s Kitchen"></a>
  <a href="midtown.jpg"><img src="midtown.jpg" width="49%" alt="Driving a yellow cab through Midtown at dusk"></a>
</p>

This is a Linux-ported fork of the game from Bijan Bowen’s Claude Opus 5.6 test. The entire game lives in a single C++ file: [`gridlock_linux.cpp`](gridlock_linux.cpp) for Linux, or [`gridlock_macos (original).cpp`](gridlock_macos%20(original).cpp) for macOS. It generates the streets, vehicles, people, sound effects and music at startup.

## Run it on Linux

Install the dependencies for your distro:

- **Arch / CachyOS:** `sudo pacman -S --needed base-devel pkgconf sdl2 cairo freetype2 fontconfig libglvnd`
- **Debian / Ubuntu:** `sudo apt install g++ pkg-config libsdl2-dev libcairo2-dev libfreetype-dev libfontconfig1-dev libgl-dev`
- **Fedora:** `sudo dnf install gcc-c++ pkgconf-pkg-config SDL2-devel cairo-devel freetype-devel fontconfig-devel mesa-libGL-devel`

Choose **Code → Download ZIP**, unzip the folder, then open a terminal in the folder containing `gridlock_linux.cpp` and run

```sh
g++ -std=c++17 -O2 -pthread gridlock_linux.cpp \
  $(pkg-config --cflags --libs sdl2 cairo freetype2 fontconfig) \
  -lGL -ldl -o gridlock
./gridlock
```

## Run it on macOS

You’ll need Apple’s Command Line Tools. If you don’t have them, run `xcode-select --install` in Terminal first.

Choose **Code → Download ZIP**, unzip the folder, then open Terminal in the folder containing `gridlock_macos (original).cpp` and run

```sh
clang++ -std=c++17 -O2 "gridlock_macos (original).cpp" -o gridlock \
  -framework Cocoa -framework OpenGL -framework CoreText \
  -framework CoreGraphics -framework AudioToolbox
./gridlock
```

The game uses macOS frameworks and needs no extra assets or libraries.

## First ride

Press **G** to grab your skateboard, **W** to push and **Space** to ollie. Land a trick or wreck a car, then hit **Z** to watch the replay.

| Key | Action |
| --- | --- |
| WASD or arrow keys | Move or steer |
| Mouse | Look around |
| F | Get in or out of a vehicle |
| G | Get on or off the skateboard |
| Space | Jump, ollie, hop or use the handbrake |
| Shift | Sprint, manual or wheelie |
| E | Talk, buy something or answer the phone |
| M | Open the city map |
| Z | Replay the last trick, stunt or crash |
| Tab | Show all controls |
| Esc | Pause |
| F11 / Alt+Enter | Fullscreen (Linux) |

Progress is saved in `~/.local/share/GRIDLOCK 02/save.txt` on Linux and `~/Library/Application Support/GRIDLOCK 02/save.txt` on macOS.
