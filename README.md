# Simple Viewer (v1.2)

**A lightweight, modern, and distraction-free image viewer with super easy crop, and other edit features.**

![Platform](https://img.shields.io/badge/Platform-Linux%20%20-orange.svg)
![License](https://img.shields.io/badge/License-GPLv3-9C1C1C.svg)
![Release](https://img.shields.io/github/v/release/ethan-mccall/simple-viewer?color=4CAF50)

---

## ✨ Features

- **Distraction-Free UI** - No menu bar; everything via right-click context menu, floating nav buttons, keyboard shortcuts, and mouse gestures
- **Powerful Crop Tool** - `C` or right-click + drag; aspect presets (Free, 1:1, 3:2, 4:3, 16:9, etc.); centered toolbar with grab bar to move the crop
- **Transforms** - Rotate left/right, mirror (`Ctrl+H`), flip (`Ctrl+V`), resize (`Ctrl+E`) - non-destructive until you save
- **Zoom, Pan & Fit** - Wheel or Ctrl++ / Ctrl+- zoom (cursor-centered), click+drag pan, F to fit; Auto Resize / crop lock / background color are remembered
- **Animation Support** - Play/pause animated GIFs and other formats with Space or P key
- **Built-in File Tools** - Save, copy image to clipboard, Copy To / Move To / Rename / Delete files without leaving the app
- **Broad Format Support** - PNG, JPEG, GIF, WebP, HEIC/HEIF, TIFF, BMP, SVG, ICO, TGA, and more

---

| Main Viewer |
|-------------|
| ![Viewer](images/screenshot-viewer.png) |

| Crop Tool |
|-----------|
|![Crop](images/screenshot-crop.gif) |

---

## 📥 Downloads & Installation

### Debian / Ubuntu
Download the latest `.deb` from the [Releases page](https://github.com/ethan-mccall/simple-viewer/releases) and run:
```bash
# Install
sudo dpkg -i simple-viewer_*.deb
sudo apt install -f

# Update
wget https://github.com/ethan-mccall/simple-viewer/releases/latest/download/simple-viewer_1.2_amd64.deb
sudo dpkg -i simple-viewer_*.deb
sudo apt install -f

# Uninstall
sudo dpkg -r simple-viewer
# or fully remove config files too:
sudo dpkg --purge simple-viewer
```

#### Snap
```bash
# Install / Update
sudo snap install simple-viewer
# or
sudo snap refresh simple-viewer

# Uninstall
sudo snap remove simple-viewer
# or fully purge:
sudo snap remove --purge simple-viewer
```
