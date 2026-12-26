# Chromebook / ChromeOS Installation Guide

**UmarTV Cinema 2027.3**

ChromeOS does not install this `.deb` package by double-clicking it in the Files app. Follow these steps to repackage it for the ChromeOS Linux container (Crostini), install its required libraries, and apply the display workaround.

## 1. Enable Linux and move the installer

1. Open **Settings → About ChromeOS → Developers**.
2. Turn on **Linux development environment** and finish the setup.
3. Open the **Files** app.
4. Move `UmarTV-Cinema_2027.3_all.deb` from **Downloads** into **Linux files**.

## 2. Repackage and install

Open the **Terminal** app. Run these commands in order:

```bash
mkdir -p ~/fix_deb/DEBIAN
dpkg-deb -x ./UmarTV-Cinema_2027.3_all.deb ~/fix_deb
dpkg-deb -e ./UmarTV-Cinema_2027.3_all.deb ~/fix_deb/DEBIAN
dpkg-deb -b ~/fix_deb ./UmarTV-Cinema_fixed.deb
sudo apt update
sudo apt install -y ./UmarTV-Cinema_fixed.deb libva-drm2 libva2 libgl1 libegl1 libxkbcommon0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-xinerama0
```

The commands extract the original package, rebuild it as `UmarTV-Cinema_fixed.deb`, update package information, and install the app with the listed libraries.

## 3. Apply the ChromeOS display workaround

ChromeOS's Wayland compositor may cause Qt6 windows to hang during startup. Run this command to configure the app launcher to use X11 and software rendering:

```bash
sudo sed -i 's|^Exec=.*|Exec=env QT_QPA_PLATFORM=xcb QT_QUICK_BACKEND=software LIBGL_ALWAYS_SOFTWARE=1 umartv-cinema|' /usr/share/applications/umartv-cinema.desktop
```

## 4. Launch UmarTV Cinema

Open your Chromebook's **Launcher → Linux apps → UmarTV Cinema**.

An internet connection is required on the first launch to finish setting up the Qt/PySide6 dependencies.

## Notes

- These instructions are specifically for the UmarTV Cinema 2027.3 Debian package on ChromeOS with the Linux development environment enabled.
- The installer filename used in these commands is `UmarTV-Cinema_2027.3_all.deb`.
- If a command reports an error, copy the full error message before trying random fixes.
