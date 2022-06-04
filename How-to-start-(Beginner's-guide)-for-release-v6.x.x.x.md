# How to start using Alienfx-gui

This document is the beginner's guide, helping to start using `AlienFX-GUI` from scratch. Please read it to understand some basic concepts and methods of the light/fan/power controls.

## Light control concept

Starting from release v6, `AlienFX-GUI` using "Grid&Zones" light control concept, instead of per-light control into previous releases.

### What is the Grid?

Grid define the position of the lights into one of your gear surface.  
For example, keyboard surface looking like this (Alienware m15R1):  
![m15R1 keyboard](https://www.notebookcheck.net/fileadmin/_processed_/e/1/csm_MG_3626_0e33011dfd.jpg)

represented as a grid like this (it has 4-zone keyboard light, not per-key):  
!["Keyboard Grid"](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui_grid_keys.png?raw=true)

Each keyboard key assigned to at least one grid cell (well... 2 cells in this case), and it's position the same as at a real keyboard.  
Other lights (like power button and touchpad (if available)) share the grid (top 2 lights in screenshot is a power key).

Your gear can have more, then one grid. For example, for notebooks, the back of the screen can be represented by a different grid (Alienware 13R2):  
![13R2 screen](https://www.notebookcheck.net/fileadmin/Notebooks/News/_nc3/15.06.16_Dell_OLED_teaser.PNG)

represented as:  
!["Screen Grid"](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui_grid_screen.png?raw=true)

### What is the Zone?

The group of the lights you want to control at once. For example, it can be keyboard row/column, WASD keys, cursor keys... And individual light (like power button) as well. Zones defined from light positions at the grid(s).

"Keyboard center-left" zone selected at this screenshot:  
!["Center-left" zone](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-colors-6.png?raw=true)

## How to start

First, you need to assign physical lights from your gear devices to the grid.  
You need to switch to "Devices and Grids" tab:  
!["Devices and Grids" tab](https://github.com/T-Troll/alienfx-tools/blob/v6concept/Doc/img/gui-devices-6.png?raw=true)

If you don't have any lights and grids detected, you will see "New device detection" dialogue.
