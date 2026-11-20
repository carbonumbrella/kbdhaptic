[English](README.md) | [Русский](README_RU.md)

> **[Download Latest Release (ZIP Asset)](https://github.com/carbonumbrella/kbdhaptic/releases/download/v0.9.3/kbdhaptic-0.9.3.zip)** | **[Release Notes & Files](https://github.com/carbonumbrella/kbdhaptic/releases)**

# kbdhaptic

[![release](https://img.shields.io/github/v/release/carbonumbrella/kbdhaptic?include_prereleases&label=release)](https://github.com/carbonumbrella/kbdhaptic/releases)

On-screen keyboard haptic feedback engine, Windows Explorer gamepad navigation, and screen auto-rotation utility for Windows 11 handheld PCs (built and verified on MSI Claw 8 AI+).

## Key Features

- **Haptic Typing Feedback:** Short vibration pulse from the handheld controller motors on every key tap on the virtual touch keyboard. Inactive outside the keyboard (desktop, games, scrolling).
- **Gamepad Typing Support:** Supports the "Game Controller" virtual touch keyboard layout, providing haptic feedback while typing with analog sticks and D-pad.
- **Explorer Navigation via Gamepad:** When a Windows Explorer window is active, the gamepad navigates files with tactile vibration confirmation: **A** opens files/folders, **Y** moves up one level, **B** navigates back, **X** opens context menu.
- **Screen Auto-Rotation Fix:** On handhelds where the hardware sensor outputs only Simple Device Orientation without continuous accelerometer streams, default Windows auto-rotation fails to activate. kbdhaptic queries the sensor directly and rotates the screen accordingly. The native Windows Quick Settings Auto-rotate toggle acts as a lock.
- Operates quietly in the system tray without requiring Administrator privileges; consumes near 0% CPU in idle.

<img src="docs/settings.png" alt="kbdhaptic Settings Window" width="640">

## Technical Details

A low-level keyboard hook captures injected touch keyboard events. While the input panel is visible (`IFrameworkInputPane`), each keypress triggers an XInput vibration burst (motor shuts off automatically via hardware timer). Windows Explorer handling polls XInput only when Explorer is the foreground window.

Tested on Intel Lunar Lake handhelds. Requires an XInput controller (slot 0) and .NET Framework 4.x (preinstalled in Windows 11).

**Auto-Rotation Subsystem:** A dedicated background thread queries the Simple Device Orientation sensor via WinRT reflection and applies rotation via `ChangeDisplaySettingsEx`. The `AutoRotation\Enable` registry flag is monitored as a master lock: toggling Auto-rotate in Windows Action Center activates or disables automatic rotation.

## Installation

Download the release archive from [Releases](https://github.com/carbonumbrella/kbdhaptic/releases) and run **Install.cmd**. It uninstalls previous builds, copies files into `%LOCALAPPDATA%\kbdhaptic`, configures a user logon task for autostart without UAC, and starts the service. The installer will prompt to import `Enable-AutoRotate.reg` to enable Windows tablet orientation flags.

## Configuration

Double-click the tray icon to open the configuration GUI:

- **Haptic Feedback:** Left (L, heavy) and Right (R, light) motor sliders, impulse length (12 to 40 ms), plus a live test button and text field.
- **Explorer:** Toggle "Gamepad buttons in Explorer".
- **Screen:** Toggle "Screen Auto-Rotation". Direction calibration is stored in `kbdhaptic.ini`: `rotateMap` maps sensor states (NotRotated, 90, 180, 270) to display orientations (0 to 3). The default `0,3,2,1` is calibrated for the MSI Claw 8 display.

## Building from Source

Run **build.cmd** (uses the built-in .NET Framework C# compiler; no Visual Studio installation required). The compiled binary outputs to `release\kbdhaptic.exe`.

## License

MIT License, see [LICENSE](LICENSE).
