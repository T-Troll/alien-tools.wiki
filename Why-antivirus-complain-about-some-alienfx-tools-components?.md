## Why did it happen?

There are two main reasons.

First, Microsoft is not friendly to open-source developers. Starting with Windows 10 release 1907, Microsoft requires a signature for every driver. Obtaining this signature is difficult and expensive, as it requires a high-grade license that costs several hundred dollars each year.  
There is no free or cheap way to obtain it. Also, this time, Microsoft marks any executable without a signature as "suspicious" too. Welcome, big corps, but not open source!

Second one - this tool works close to hardware. I need low-level methods to control fans and powers; the use of low-level methods makes antivirus suspicious. 
## Why does the antivirus complain in this case?

Modern antivirus not only complains about dangerous software but often complains about "unwanted" (especially Microsoft ones). Like game cheats, cracks, etc. For Defender, it's this case. For example, one of the [clean false-positives](https://github.com/T-Troll/alienfx-tools/issues/607)

For others, some low-level methods look suspicious. For example, here is a VirusTotal [report](https://www.virustotal.com/gui/file/99b49f3e549007477d58fad82b28528564d2229713a78b0d3b8c90c91369eadf); let's check it:
![VirusTotal report](https://github.com/T-Troll/alienfx-tools/blob/master/Doc/img/virusTotal.png?raw=true)

So, what did we see?
- Detect debug environment: True, but, in fact, it's just reading the process list to switch profiles after the running app is detected.
- Contains PE: False. No binary data inside any tool.
- Calls WMI: True. All fan and power control for the V2 fan SDK utilize WMI calls (as well as AWCC). For the V1 fan SDK, it's even worse — I use a hack method to load my unsigned driver for ACPI method calls (working on top of the standard acpi.sys).
- Long Sleeps: True. I can decrease it, but your CPU will be fried with useless load and WMI calls. I prefer not to interfere with your apps and games' performance if not needed.

## Is it dangerous?

Decide yourself. I can only mention about 100% of the source code available in this repository, so you can download it, check it, and build the tools themselves.

## I know how to solve it the other way!

You are welcome to open an issue/contact me in the Discord server and discuss!
