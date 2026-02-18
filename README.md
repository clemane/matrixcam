# matrixcam

**You ARE the Matrix. Rain falls only on you.**

A real-time Matrix digital rain effect driven by your webcam. Your silhouette controls the rain — bright areas glow, dark areas fade, and depth affects the speed of falling characters.

```
 ╔══════════════════════════════════════════╗
 ║  0 1 +   ~   0   9     3 ~ 7 + 2   0   ║
 ║    2   5 < 7   =   1 +   8   > 4 ~     ║
 ║  8   = 3   0 ~ 5   < 2   + 7   1 = 9   ║
 ║    6 + ~ 1   > 4   8   0 ~ 3   < 5     ║
 ║  ~ 9   7   + 2   6 > 1   = 0   8 ~ 4   ║
 ╚══════════════════════════════════════════╝
```

## Features

- **Webcam-driven rain** — luminance from your camera controls character brightness and rain speed
- **8 color themes** — green (classic), pink, cyan, red, blue, yellow, purple, white
- **Auto-gamma correction** — adapts to your lighting conditions automatically
- **Mirror mode** — enabled by default for a natural feel
- **Terminal-responsive** — adapts to any terminal size in real time
- **Depth-aware speed** — rain falls faster in brighter areas, creating a 3D effect
- **Glow effect** — bright trail heads blend toward white for extra pop

## Requirements

- Python 3
- A webcam
- A terminal with 256-color / true-color support
- Linux (uses POSIX terminal APIs)

## Installation

```bash
git clone https://github.com/clemane/matrixcam.git
cd matrixcam
python -m venv .venv
source .venv/bin/activate
pip install opencv-python-headless numpy
```

## Usage

```bash
source .venv/bin/activate
python matrixcam
```

### Options

| Flag | Description |
|------|-------------|
| `-c`, `--camera ID` | Camera device index (default: `0`) |
| `--no-mirror` | Disable horizontal mirror |

```bash
# Use second camera, no mirror
python matrixcam -c 1 --no-mirror
```

### Fullscreen (Konsole)

The included wrapper can launch in a fullscreen Konsole window:

```bash
./matrixcam-wrapper --max
```

## Controls

| Key | Action |
|-----|--------|
| `q` / `ESC` | Quit |
| `c` | Cycle color theme |
| `m` | Toggle mirror mode |
| `+` / `-` | Adjust rain speed |
| `a` / `z` | Manual brightness (gamma) |
| `g` | Toggle auto-gamma |

## How it works

1. **Capture** — OpenCV grabs frames from your webcam
2. **Process** — CLAHE histogram equalization + gamma correction normalize brightness
3. **Map** — Each pixel's luminance maps to a character brightness via a lookup table
4. **Rain** — Multiple rain drops per column fall at depth-aware speeds, with glowing heads
5. **Render** — ANSI true-color escape codes paint the terminal at full speed

## License

MIT
