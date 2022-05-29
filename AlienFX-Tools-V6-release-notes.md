# What's new in AlienFX-Tools release 6

**WARNING!** If you plan to migrate from version 5 or earlier, first run `alienfx-conv` from alienfx-tools folder to convert setting to the new format!

`AlienFX-GUI` was completely rebuild, about 70% of code is new or rewrote.

Most important, the approach to light control changed.

Instead of light names and per-light configuration, all control related to spatial grid (not only light IDs, but also it's location at device) and the light zones, defined from it. It's way less difficult to define at first start, as well as control. Also, it gives a possibility to create position-related effects (some simple already present, more to come!).

The rest of UI changed too, to provide functionality grouping (Lights, Fans and powers, Profiles, Settings).

## "Devices and Grids" tab

!["Devices and Grids" tab](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-devices-6.png?raw=true)

Main zone is light grid. It's positional map of lights at the device - so it can be "Front" for desktops, "Back" for monitors, "Front screen", "Rear screen" and "Keyboard" for notebooks and so on.

At first start, only one zone "Main" defined, but you can add new one by pressing "+" button. "-" button removes current grid.  
Double-click on grid name to rename it as you wish.

Grid sizes are tricky. Minimal is 3x3, OK for screen panels and monitors, but for keyboards - count your key rows and columns. Some keyboards (like mine) have different key count from row to row, you can use maximal one or, like me, use 2x or 4x from maximal keys in row - this can give you a possibility to define key position more precisely, but with more effort.

Use sliders near the grid to change its size.

Grid represents all assigned lights (in different colors), one of them is selected - it's highlighted at your real device light as well.  
Right-top ("Light") block provides information about selected light (ID, flags, selection color (both for device and grid), and name - now it's optional).

Light block have some navigational buttons. "|<" select the first light assigned at device (the smallest ID), ">|" advance to last light assigned at device (the biggest ID), "<" and ">" decrease and increase light ID (assigned or not).  
"Reset" button removes light name and clean all light assigns from grids (in fact, also remove light mapping completely), so use it if you don't want to control this light anymore.  
After reset or if the light was not assigned to grid or named before, light name will be "not used". You can just press ">" for next light if this one not used at your device.
You can use keyboard shortcuts to select light:
- Shift+Left - previous
- Shift+Right - next
- Shift+Home - first
- Shift+End - last

You can also left-click at non-selected light at light grid to select it.

Left-click on an empty grid position to assign it to the current light (you can also left-click and drag to select a square zone). Non-empty (assigned to other lights) positions will not be changed. Left-click the already selected position to remove selection (for current light only).  
Right-click on grid to remove selection from position, even if not assigned to current light.  
The "X" button at the right-bottom corner of the grid clear it from all lights.

The rest of tab is the same as V5.

Notes:
- Yes, you can mix lights from different devices at one grid.
- Yes, one light can be assigned to many grids.
- Yes, you can resize grid any time, but some light position will be lost in case you decrease the size.

## "Colors" tab

!["Colors" tab](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-colors-6.png?raw=true)

The new zones on "Colors" (and, in fact, all light-control-related tabs) are light grids and "Zones". Grid cell color represent prediction of the final light colors (from-to), based on all zones setting (colors, monitoring, haptics) and selected effect's mode (like "Light info" block before).  

"Zones" block is similar to "Groups" (in fact, your old groups will be present here in case you define some before) for different selections from grids, so you can define a new zone by pressing "+" button and then select a shape from the grid. The right column shows how many physical lights assigned to this zone.  

Double-click at zone to edit its name, press "-" button to remove it (but you can have a warning if this zone used at different profiles, and only zone settings will be removed in this case).

Another change here is "Gauge" block. It defines how the zone will react to multi-colors set (now it's supported at Colors, Monitoring and Haptics).  
"Off" gauge set all lights at the zone to same color (or hardware effect if defined), "Horizontal/Vertical/Diagonal" define the direction of color changes, "Gradient" create a color blending between first and last color depends on light position.

Left-Click or Click-and-drag at the grid to add positions (and corresponding lights) to the selected zone, left-click at an already selected position to remove it.  
"X" button remove all selected positions from grid.

The rest is the same as V5, but some notes:
- You can add lights from multiply grids to one zone, but light positions will be related to both grids, so some mess in gauge/gradient possible.
- Setting zone to gauge/gradient disable hardware effects ("Actions") for it, but if you have at least 2 actions, it will be used for gauge/gradient fill.

## "Haptics" tab

!["Haptics" tab](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-haptics-6.png?raw=true)

As well as zones and grids, frequency selection method is changed to graphical here.

First, create/select Reactions Group, then left-click to spectrum bar to add/remove frequency from it.  
Red line presents maximal reaction power (formerly hi-cut), green line - minimal reaction power (formerly low-cut). You can click and drag it to desired position.  
"X" button clear all frequencies from selected group, "-" removes it.
Then mouse pointer inside the spectrum window, you will see a tool tip with frequency range and power for current mouse position.

## "Profiles" tab

!["Profiles" tab](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-profiles-6.png?raw=true)

Take a look at "Light settings" block. It defines what kind of settings you want to alter (reset or copy from active profile to selected one).

Yes, haptics and ambient settings are not global anymore, but per-profile!

## Other notes and issues

- For settings converted from older (V5) release, there are some rules:
  - Individual light settings converted to zones with the light name
  - Groups are converted to same-name zone
  - Ambient and Haptics settings copied both to default profile and to all profiles set to corresponding effect
- "Detect lights"/"Save lights"/"Load lights" at "Devices and Grids" tab DOES NOT save/load grids settings for now. I'm working on it.
- Fan monitoring method changed - now fans speed down slower, giving some time to drop temperature.
- It should be a lot of bugs...
