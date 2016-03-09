``In this case, BeagleBone Black is configured as connection of the MCU to the PC. Linux kernel is configured ot use CDC_NCM USB driver. In device is present virtual network device usb0. The device is configured as ethernet interface over USB. The output is shown on ifconfig -a command result:

`eth0      Link encap:Ethernet  HWaddr 84:EB:18:E3:FD:2C`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet addr:192.168.11.2  Bcast:192.168.11.3  Mask:255.255.255.252`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`UP BROADCAST MULTICAST  MTU:1500  Metric:1`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX packets:0 errors:0 dropped:0 overruns:0 frame:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TX packets:0 errors:0 dropped:0 overruns:0 carrier:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`collisions:0 txqueuelen:1000`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Interrupt:56`<br/>

`lo        Link encap:Local Loopback`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet addr:127.0.0.1  Mask:255.0.0.0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet6 addr: ::1/128 Scope:Host`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`UP LOOPBACK RUNNING  MTU:65536  Metric:1`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX packets:4 errors:0 dropped:0 overruns:0 frame:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TX packets:4 errors:0 dropped:0 overruns:0 carrier:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`collisions:0 txqueuelen:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX bytes:352 (352.0 B)  TX bytes:352 (352.0 B)`<br/>

`usb0      Link encap:Ethernet  HWaddr 42:BE:7A:12:32:4B`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet addr:192.168.140.218  Bcast:192.168.140.219  Mask:255.255.255.252`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet6 addr: fe80::40be:7aff:fe12:324b/64 Scope:Link`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX packets:345 errors:0 dropped:3 overruns:0 frame:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TX packets:57 errors:0 dropped:0 overruns:0 carrier:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`collisions:0 txqueuelen:1000`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX bytes:33723 (32.9 KiB)  TX bytes:10920 (10.6 KiB)`<br/>