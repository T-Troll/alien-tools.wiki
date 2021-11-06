AlienFX-tools support virtually any Alienware and Dell G-series devices.

For light control, 7 different protocols are implemented:
- APIv0 - ACPI-controlled lights, 8-bit color (Aurora desktops - Aurora R7)
- APIv1 - 8-bytes command, 8-bit color (The oldest devices - m11x, m14x, m15x)
- APIv2 - 9-bytes command, 4-bit color (Old devices - 13R2, 17R2)
- APIv3 - 12-bytes command, 8-bit color (Newer devices - 17R3)
- APIv4 - 34-bytes command, 8-bit color (Most current devices - m15/m17 any release, x15/x17, Area51mR2, Dell G-series)
- APIv5 - 64-bytes command, 8-bit color (Devices with per-key RGB keyboard (DARFON OEM) - m15/17R3 and higher, x15/x17)
- APIv6 - 65-bytes command, 8-bit color (Alienware monitors (Microchip OEM))

For fan/power control, 5 different protocols are implemented:
- AMW1 Notebook - Custom AWCC interface, boost-controlled fans, power (can be fake) and Nvidia GPU power control (Most current devices - m15/m17 any release, x15/x17, Area51mR2)
- AMWW Notebook - Custom AWCC interface, boost-controlled fans, power (can be fake) and Nvidia GPU power control (Most Dell G-series notebooks)
- AMW3 Notebook - Custom AWCC interface, boost-controlled fans, power control (Dell G5 15, some other AMD-based)
- AMW1 Desktop - same like notebook, but have different command codes, and no GPU power control (Aurora desktops)
- AMW0/EC0 Notebook - EC0 calls interface, direct fan control (Older Alienware/Dell notebooks, now only 13R2 supported)

External mouses and keyboards are not supported yet, feel free to open an issue if you want to add support for it, but be ready to help with testing!
Some monitors are supported in beta.

