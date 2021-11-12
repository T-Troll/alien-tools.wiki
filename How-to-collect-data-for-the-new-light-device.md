If you want me to add new Alienware hardware device, this steps can be done:

1. Located your device into Windows Device manager.
2. Select it, then switch Device manager into "device by connection" mode ("View"->"Device by connection").
3. Your device can be standalone (level up is USB hub/controller), or a part of "USB composite device". In first case, just open device properties, switch to "Details" page, choose "Hardware IDs" from dropdown list and write down device VID/PID. For composite device, you need to do so for ALL devices under composite device, as well as composite device itself.
4. Install [USBPcap](https://desowin.org/usbpcap/).
5. 