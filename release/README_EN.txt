kbdhaptic: touch-keyboard haptic feedback for MSI Claw (Windows 11)
====================================================================

What it does
------------
Gives a short controller vibration pulse on every key tap of the Windows
on-screen (touch) keyboard. Outside the keyboard (desktop, games, scrolling)
it stays silent. Runs in the background with a tray icon.

Supports the "Gamepad" touch-keyboard layout: haptic feedback also works
when typing with a controller.

Includes orientation-sensor screen auto-rotation for handhelds where native
Windows auto-rotation does not engage (see Auto-rotation below).

How it works
------------
Catches injected key presses with a low-level keyboard hook and, while the
touch keyboard is open, pulses the controller motors via XInput. No admin
rights required.

Installation
------------
Run Install.cmd. It copies kbdhaptic.exe to %LOCALAPPDATA%\kbdhaptic,
registers a logon autostart task, creates a desktop shortcut, and launches
it. At the end it offers to enable Windows auto-rotation support.

Screen auto-rotation
--------------------
To enable rotation, Windows needs tablet auto-rotate registry flags.
Enable-AutoRotate.reg writes them under HKLM (requires admin rights and a
reboot or sign-out). While disabled, the toggle in Settings stays locked.
kbdhaptic performs the rotation itself, and the Windows Auto-rotate quick
setting acts as the on/off lock.

Uninstall
---------
Run Uninstall.cmd (removes the app, logon task, and shortcut).

Settings
--------
Single-click the blue keyboard icon in the tray to open Settings:
  - Small motor (R):   high-frequency motor, crisp click feel.
  - Large motor (L):   low-frequency motor, deeper rumble.
  - Pulse length:      12..40 ms.
  - Test pulse:        fires a sample pulse with current sliders.
  - Input field:       tap and type to feel live feedback.
  - Gamepad buttons in Explorer: when File Explorer is focused (never in
                       games or other apps), triggers actions with haptics:
                         A: open (Enter)
                         Y: up a level (Alt+Up)
                         B: back (Alt+Left)
                         X: context menu
  - Screen auto-rotation: toggle under Screen (unlocked after registry setup).
  - Language:          Auto (follows Windows display language), RU, or EN.
Tray menu: Settings, Enabled, Exit.
All settings are saved to kbdhaptic.ini next to kbdhaptic.exe.

Files
-----
kbdhaptic.exe          single-file executable (.NET Framework 4.x built into Windows)
kbdhaptic.ini          settings file (created on first run)
Enable-AutoRotate.reg  optional Windows auto-rotation support
