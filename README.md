# matrixcam

**You ARE the Matrix. Rain falls only on you.**

A real-time Matrix digital rain effect driven by your webcam. Your silhouette controls the rain — bright areas glow, dark areas fade, and depth affects the speed of falling characters.

```
 +--------------------------------------------+
 |  0 1 +   ~   0   9     3 ~ 7 + 2   0      |
 |    2   5 < 7   =   1 +   8   > 4 ~        |
 |  8   = 3   0 ~ 5   < 2   + 7   1 = 9      |
 |    6 + ~ 1   > 4   8   0 ~ 3   < 5        |
 |  ~ 9   7   + 2   6 > 1   = 0   8 ~ 4      |
 +--------------------------------------------+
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

---

## KDE Plasma Lockscreen Mode

matrixcam can replace your KDE Plasma lockscreen wallpaper with a live Matrix rain feed, complete with face recognition and auto-unlock.

### What it does

- Renders full Matrix rain at 1920x1080 @ 15fps as JPEG images
- Recognizes known faces from reference photos (bright green contour + name)
- Unknown faces appear with red Matrix rain contour
- Auto-unlocks the session when the owner's face is detected
- Blocks login input when only unknown faces are visible

### Additional dependencies

```bash
source .venv/bin/activate
pip install face_recognition
```

> **Note:** `face_recognition` requires `dlib`, which needs `cmake` and a C++ compiler.
> On Arch/Manjaro: `sudo pacman -S cmake`

### Setup

#### 1. Add reference faces

Place photos of known people in the `faces/` directory (not tracked by git):

```bash
mkdir -p faces
cp ~/my-photo.jpg faces/clement.jpg
```

The filename (without extension) becomes the display name. The file named `clement` is treated as the owner for auto-unlock.

Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`

#### 2. Configure auto-unlock (optional)

To allow the daemon to unlock your session when it sees you:

```bash
sudo visudo -f /etc/sudoers.d/matrixcam-unlock
```

Add this line (replace `clement` with your username):

```
clement ALL=(ALL) NOPASSWD: /usr/bin/loginctl unlock-session *
```

#### 3. Install the QML lockscreen component

Copy the QML files to your Plasma look-and-feel theme. Example with Nordic-darker:

```bash
# Backup originals
LOCKDIR="$HOME/.local/share/plasma/look-and-feel/Nordic-darker/contents/lockscreen"
cp "$LOCKDIR/LockScreenUi.qml" "$LOCKDIR/LockScreenUi.qml.bak"

# Copy matrixcam QML
cp lockscreen/MatrixWallpaper.qml "$LOCKDIR/"
```

Then edit `LockScreenUi.qml` and replace the `WallpaperFader` component with:

```qml
MatrixWallpaper {
    anchors.fill: parent
    clock: clock
    mainStack: mainStack
    footer: footer
}
```

You also need to deploy to the system lockscreen directory:

```bash
sudo cp "$LOCKDIR/MatrixWallpaper.qml" /usr/share/plasma/shells/org.kde.plasma.desktop/contents/lockscreen/
sudo cp "$LOCKDIR/LockScreenUi.qml" /usr/share/plasma/shells/org.kde.plasma.desktop/contents/lockscreen/
```

#### 4. Start the daemon

Create a systemd user service at `~/.config/systemd/user/matrixcam-feed.service`:

```ini
[Unit]
Description=MatrixCam webcam brightness feed for lockscreen
After=graphical-session.target

[Service]
ExecStart=/path/to/matrixcam/.venv/bin/python /path/to/matrixcam/matrixcam-lockscreen-feed
Restart=always
RestartSec=2

[Install]
WantedBy=graphical-session.target
```

Then enable and start it:

```bash
systemctl --user daemon-reload
systemctl --user enable --now matrixcam-feed.service
```

#### 5. Verify

Lock your screen (`Super+L`) — you should see the Matrix rain with your webcam silhouette. If your face is in `faces/`, you'll see your name in the bottom-left corner with a bright green face contour, and the screen will auto-unlock.

### Configuration

Key constants in `matrixcam-lockscreen-feed`:

| Constant | Default | Description |
|----------|---------|-------------|
| `FPS` | `15` | Rendering framerate |
| `SCR_W` / `SCR_H` | `1920` / `1080` | Output resolution |
| `FACE_DETECT_INTERVAL` | `10` | Run face recognition every N frames |
| `AUTH_GRACE` | `3.0` | Seconds to keep session unlocked after owner disappears |

### How the lockscreen works

1. The daemon captures webcam frames at 640x480
2. Each frame is downscaled to a character grid (174x67 cells)
3. Pre-computed colored tile arrays (green/red/bright x 64 levels x 16 chars) are assembled into a full 1920x1080 image
4. Face recognition runs every 10 frames using `face_recognition` (HOG model)
5. Known faces get bright green landmark contouring, unknown faces get red
6. The image is written atomically to `/tmp/matrixcam-frame-{0,1}.jpg` (double-buffered)
7. The QML component alternates between the two files every 66ms

## License

MIT
