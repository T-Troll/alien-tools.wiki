This page describes how to start using tools first time, define your system-related settings and check its functionality.

## Light control first-time setup

This is a one-time operation to detect/set your system lights, it will be stored in configuration profile and used for all tools later.

### Lights mapping
1. Start `AlienFX-GUI`.
2. If you have message "No Alienware light devices detected", you light devices not supported yet or Windows does not detect it, and light control not available for your system yet. The exception here is ACPI-controlled lights (Alienware Aurora R6-R8). If you have one of these systems, press "Yes" in message dialogue, cancel detection dialogue, switch to "Settings" tab and check "Enable fan control" checkbox, then restart app.
3. After any light device detected, you will see "New device detection" dialogue. Left side is the list of devices detected as present into your system, right side is possible alternatives from my device's database for each of them.
4. Select devices into this dialogue one-by-one, and choose the correct alternative for each of them. If your device not listed, DO NOT select other "close" device - they all have different mappings and settings, just select "Manual" - you define lights by yourself later.
5. Press "OK" to apply pre-defined settings for your devices.
6. In case all of your devices detected, go to "Lights setup" topic below.
7. If some devices not detected, you need to define lights for it by yourself. To doing this:
7.1 Select device not detected into "Devices:" dropdown box.
7.2 You can change device name (f.e. "m15R5 RGB keyboard") by entering it into this box after selection.
7.3 Now tricky part. Press "+" button above "Lights" list, it will add light into it.
7.4 Check which light change color to green (you can change this color pressing "Test color" button and selecting other one).
7.5 If you found a light becoming green, double-click at light name and type its name there, press Enter then finish.
7.6 If you have no reaction, this means no light with this ID at your system, just continue to add new one.
7.7 Continue from 7.3 until all lights will be defined. Previously defined lights will change color to black.
7.8 You can remove unused lights pressing "-" button - both after adding them all (recommended) or at point 7.6.

What also good to know about this operation:
- Some systems (Alienware Aurora R10-R13) will be detected as "Notebook" at point 3, because they use notebook light control chip.
- Some systems (m15R2-R7) with 4-zone (not per-key) RGB keyboard can have separate "phantom" keyboard device. Ignore it, keyboard lights controlled by main device in this case.

### Lights setup

Now we have lights defined, but without any settings applied to them. This kind of lights will participate in global operations (like on/off/diming), but will not change it colors by application. So, default colors should be selected for them:
1. Switch to "Color" tab.
2. Select light from the list.
3. Press "+" button under "Effects" list to add new effect.
4. Keep effect type "Color" for now, change it by pressing "Color" button at right or double-clicking color preview at "Effects" list.
5. You will see the result of your settings immediately.
6. Continue from point 2 until you define colors for all lights.

What also good to know about this operation:
- You can press "Set all" button. In this case, all lights colors and effects will be copied from the selected one.
- You can play with effects (it's hardware effects, provided by your light control chip), but keep in mind:
  - Some of them (f.e. Morph) require at least 2 effects to operate.
  - Most of them require non-default values for Speed and Length to operate - don't forget to move it a bit for check.

Initial setup complete, you can now play with hardware and software effects, profiles, light groups!
