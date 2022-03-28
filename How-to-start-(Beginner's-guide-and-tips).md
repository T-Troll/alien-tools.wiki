This page describes how to start using tools first time, define your system-related settings and check its functionality.

## Light control first-time setup

This is a one-time operation to detect/set your system lights, it will be stored in configuration profile and used for all tools later.

### Lights mapping
1. Start `AlienFX-GUI`.
2. If you have message "No Alienware light devices detected", you light devices not supported or Windows does not detect it, and light control not available for your system yet. The exception here is ACPI-controlled lights (Alienware Aurora R6-R8). If you have one of these systems, press "Yes" in message dialogue, cancel detection dialogue, switch to "Settings" tab and check "Enable fan control" checkbox, then restart app.
3. After any light device detected, you will see "New device detection" dialogue. Left side is the list of devices detected as present into your system, right side is possible alternatives from my device's database for each of them.
4. Select devices into this dialogue one-by-one, and choose the correct alternative for each of them. If your device not listed, DO NOT select other "close" device - they all have different mappings and settings, just select "Manual" - you define lights by yourself later.
5. Press "OK" to apply pre-defined settings for your devices.
6. In case all of your devices detected, go to "Lights setup" topic below.
7. If some devices not detected, you need to define lights for it by yourself. To doing this:
    1. Select device not detected into "Devices:" dropdown box.
    2. You can change device name (f.e. "m15R5 RGB keyboard") by entering it into this box after selection.
    3. Now tricky part. Press "+" button above "Lights" list, it will add light into it.
    4. Check which light change color to green (you can change this color pressing "Test color" button and selecting other one).
    5. If you found a light becoming green, double-click at light name and type its name there, press Enter then finish.
    6. If you have no reaction, this means no light with this ID at your system, just continue to add new one.
    7. Continue from 7.3 until all lights will be defined. Previously defined lights will change color to black.
    8. You can remove unused lights pressing "-" button - both after adding them all (recommended) or at point 7.6.

I will appreciate if you share your manually-defined lights for community. To do so, press "Save lights" button (it also can be used for backup), and share the text file with light settings it generates with me.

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

## Fan control first-time setup

1. Start `AlienFX-GUI` (in case you need both lights and fans control) or `AlienFan-GUI` (in case you need fan control only).
2. For `AlienFX-GUI`, switch to "Settings" tab and check "Enable fan control".
3. You can have error message "Fan control didn't start" - this means you system not supported yet. Feel free to open issue here to support it.
4. For `AlienFX-GUI`, switch to "Fans" tab.
5. Switch Power Mode to "Manual".
6. Select temperature sensor you like from left list.
7. Check the fans it should control into middle fans list (usually first one is CPU fan, second one is GPU for notebooks).
8. Define boost curve for each of checked fans:
    1. You can click anywhere inside the fan curve window to add a new point into it (or click on an existing point to drag it to the other position).
    2. Keep pressing left mouse button to drag new point to desired temperature/boost position.
    3. You can click right mouse button to any point to remove it.
9. Continue from point 6 for different sensor/fans combination.

What also good to know about fan control:
- It's a good idea to run `AlienFan-OverBoost` once - it will detect possibility and values to run fans over 100% of nominal. This operation took some minutes, and require no other fan control apps running (so quit AlienFX/AlienFan GUI before run it).
- Fan boost can only be controlled in Manual Power mode. It will not work (but can be defined/modified) if any other mode selected.
- Power modes is the same as "Thermal" profiles into AWCC, so you can check (and rename) it according to your system settings.
- There are system keyboard shortcuts to change Power Mode - CTRL+ALT+0 for manual, CTRL+ALT+1..5 for pre-defined by system.


Good luck and feel free to discus here or at Discord support server!

