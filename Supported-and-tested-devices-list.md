AlienFX-tools support virtually any Alienware and Dell G-series devices.

For light control, 7 different protocols are implemented:
- APIv0 - ACPI-controlled lights, 8-bit color, no effects, no hardware dim/on/off (Aurora desktops - Aurora R7)
- APIv1 - 8-bytes command, 8-bit color, 2 effects, power button, hardware on/off (The oldest devices - m11x, m14x, m15x)
- APIv2 - 9-bytes command, 4-bit color, 2 effects, power button, hardware on/off (Old devices - 13R2, 17R3)
- APIv3 - 12-bytes command, 8-bit color, 2 effects, power button, hardware on/off (Newer devices - 17R5)
- APIv4 - 34-bytes command, 8-bit color, 7 effects, power button, hardware dim/on/off (Most current devices - m15/m17 any release, x15/x17, Area51mR2, Dell G-series)
- APIv5 - 64-bytes command, 8-bit color, 9 global effects, hardware dim/on/off (Devices with per-key RGB keyboard (DARFON OEM) - m15/17R3 and higher, x15/x17)
- APIv6 - 65-bytes command, 8-bit color, 2 effects (not supported yet), hardware dim (Alienware monitors (Microchip OEM)) - NOT TESTED!
- APIv7 - 65-bytes command, 8-bit color, 2 effects (not supported yet), hardware dim/on/off (Alienware mouses (Primax OEM)) - NOT TESTED!

For fan/power control, 5 different protocols are implemented:
- AMW1 Notebook - Custom AWCC interface, boost-controlled fans, overboost, power and Nvidia GPU power control (Most current devices - m15/m17 any release, x15/x17, Area51mR2)
- AMWW Notebook - Custom AWCC interface, boost-controlled fans, power and Nvidia GPU power control (Most Dell G-series notebooks)
- AMW3 Notebook - Custom AWCC interface, boost-controlled fans, overboost, power control (Dell G5 15, some other AMD-based)
- AMW1 Desktop - same like notebook, but have different command codes, and no GPU power control (Aurora desktops)
- AMW0/EC0 Notebook - EC0 calls interface, direct (PWM) fan control, overboost (Older Alienware/Dell notebooks, now only 13R2 supported)

External mouses and keyboards are not supported yet, feel free to open an issue if you want to add support for it, but be ready to help with testing!
Some monitors are supported in beta.

Tested devices:
- `Alienware Area51m-R2` Per-key keyboard lights (API v4 + API v5)
  - APIv5 for keyboard lights, APIv4 for rest (tron, power)
  - AMW1 fan control
- `Alienware m15R3-R4` Per-key keyboard lights (API v4 + API v5)
  - APIv5 for keyboard lights, APIv4 for rest (tron, power)
  - AMW1 fan control
- `Alienware m15R1-R4` 4-zone keyboard lights (API v4)
  - APIv4 for all lights, including 4 keyboard zones
  - AMW1 fan control
- `Alienware m17R1` (API v4)
  - APIv4 for all lights, including 4 keyboard zones
  - AMW1 fan control 
- `Dell G7/G5/G5SE` (API v4)
  - APIv4 for all lights, including 4 keyboard zones
  - AMW1/AMWW(SE)/AMW3(G5 15) fan control
- `Alienware 17R5` (API v3)
  - APIv3 for all lights, including 4 keyboard zones
  - AMW0 fan control (not tested, maybe need new profile)
- `Alienware 13R2` (API v2)
  - APIv2 for all lights, including 4 keyboard zones
  - AMW0 fan control
- `Alienware M14x` (API v1)
  - APIv1 for all lights, including 4 keyboard zones
  - No fan control (for now)
- `Alienware Arena R7` (API v0 (ACPI))
  - APIv0 for all lights
  - AMW1 fan control