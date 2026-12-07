# DualSense Companion

A basic companion app for DualSense and DualShock 4 controllers for Windows. It emulates an Xbox 360 controller so you can play almost all PC games with your PlayStation controller!

## Patch Notes - VERSION 2.3

- Added bottom navigation buttons for direct access to each page.
- Improved window resizing to reduce flicker and stutter.
- Added an optional **Start with Windows** toggle on the Controller page.

## Patch Notes - VERSION 2.1

- Redesigned the UI from a tree layout into pages.
- Added the requested battery indicator.
- Minimize the app to the system tray instead of the taskbar.
- Cleaned up the repository by removing files accidentally added to the wrong directory.

## Patch Notes - VERSION 2.0

Proud to announce: VERSION 2.0!!!!

### New Features

- 4 Configuration Profiles - Added support for four separate configuration map profiles.
- Controller Selection - Added a controller listing for easier device selection.
- XInput Support - Added support* for XInput-compatible controllers.
- Bluetooth Light Control - Added the ability to control controller LED lighting over Bluetooth.
- Joystick Anti-Deadzones - Added anti-deadzone configuration for both joysticks.
- Trigger Deadzone Settings - Added configurable deadzones and anti-deadzones for triggers.
- Touchpad Mapping - Added support for mapping controller touchpad inputs.
- System Tray - Minimizing the app hides it in the system tray with restore and exit options.

### Notes

Only button mapping and deadzones are available to XInput controllers.

## Quick-start tutorial

1. Connect your DualSense, DualShock 4, or supported XInput controller and launch the app.
2. On the **Controller** page, click **Select**, refresh the list if needed, choose your controller, and click **Apply**.
3. Turn **Controller emulation** on. The status area shows the connection state. The battery indicator displays **USB** for a wired PlayStation controller or a percentage for a Bluetooth PlayStation controller.
4. Use **Next** and **Back** at the top to move between pages. The page number is shown at the bottom:
   - **Joystick Deadzones** — adjust the deadzone and anti-deadzone for each stick. The lightbar color control is also on this page.
   - **Trigger Deadzones** — adjust the deadzone and anti-deadzone for each trigger.
   - **Button Mapping** — choose one of the four configuration slots, then assign each PlayStation button to an Xbox 360 button. Choose the empty option to disable a mapping, or **Config map** to make a button switch between slots.
5. Settings are saved automatically. Minimize the window to send it to the system tray; use the tray icon to restore or exit the app.

## Credits to the original: https://github.com/Sar1911/DualSenseCompanion

What This App Can Do:
1. Xbox 360 controller emulation for a single DualSense (PS5) or DualShock 4 (PS4) controller.
2. USB and BT connectivity support.
3. Rumble support.
4. Automatic hiding of original controller to prevent double input.
5. Dependency check and install on startup.
6. Desktop controls to enable or disable controller hiding and Xbox 360 emulation.
7. Optional Xbox rumble mirrored as adaptive-trigger vibration on DualSense controllers.
8. LED color control (USB and Bluetooth)
9. Button Remapping
10. Joystick center deadzone configuration

The adaptive-trigger vibration toggle is only available when a DualSense is detected.

DualShock 4 controllers do not support adaptive triggers and are not sent trigger effects.

The Joystick Deadzones page includes separate deadzone and anti-deadzone settings for the left and
right sticks (0–50% each; 0% disables that stick's deadzone) and a lightbar color picker for
DualSense and DualShock 4 controllers.

The Trigger Deadzones page provides deadzone and anti-deadzone settings for both triggers. The
Button Mapping page lets you remap each supported digital PlayStation button to any Xbox 360 button;
L2/R2 remain analog triggers.

Settings are loaded from and saved to `config.txt` beside the application, and the chosen lightbar color is applied when a supported controller connects.

Crash and unexpected controller-disconnect reports are written as timestamped `.txt` files
to the `crash` folder beside the running application. After a controller disconnects, the app
now retries the HID connection; output reports use the length advertised by the connected device.

Roadmap:
1. Option to enable automatic startup with Windows.

The window uses `DualSenseCompanion\img\background.jpg` and
`DualSenseCompanion\img\logo.jpg`; replace these files to customize its artwork.

A huge thanks goes to:
1. ViGEm (Virtual Gamepad Emulation Driver) – For providing the essential Xbox 360 controller emulation.
2. HidHide – For allowing HID device filtering and hiding.
3. HidSharp – For handling HID device communication in C#.
4. Linux Kernel (hid-playstation.c) – For documentation on DualSense Controller.
5. The awesome Open-Source Developers & Community Discussions – For shared knowledge on DualSense input/output handling.

Build with: 'dotnet build "C:\path-to-file\DualSenseCompanion-master\DualSenseCompanion.sln" -c Release'
The executable should be under DualSenseCompanion\bin\Release\net8.0-windows10.0.26100.0
You’ll need the .NET 8 SDK.
