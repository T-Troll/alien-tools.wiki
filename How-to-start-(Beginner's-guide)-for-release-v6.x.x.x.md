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

