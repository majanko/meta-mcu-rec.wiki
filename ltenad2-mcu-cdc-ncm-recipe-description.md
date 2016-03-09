In this case, BeagleBone Black is configured as connection of the MCU to the PC. Linux kernel is configured to use CDC_NCM USB driver. In device is present virtual network device usb0. The device is configured as ethernet interface over USB. The output is shown as ifconfig -a command result:

`eth0      Link encap:Ethernet  HWaddr 84:EB:18:E3:FD:2C`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet addr:192.168.11.2  Bcast:192.168.11.3  Mask:255.255.255.252`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`UP BROADCAST MULTICAST  MTU:1500  Metric:1`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX packets:0 errors:0 dropped:0 overruns:0 frame:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TX packets:0 errors:0 dropped:0 overruns:0 carrier:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`collisions:0 txqueuelen:1000`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Interrupt:56`<br/>

`usb0      Link encap:Ethernet  HWaddr 42:BE:7A:12:32:4B`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet addr:192.168.140.218  Bcast:192.168.140.219  Mask:255.255.255.252`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inet6 addr: fe80::40be:7aff:fe12:324b/64 Scope:Link`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX packets:345 errors:0 dropped:3 overruns:0 frame:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TX packets:57 errors:0 dropped:0 overruns:0 carrier:0`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`collisions:0 txqueuelen:1000`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`RX bytes:33723 (32.9 KiB)  TX bytes:10920 (10.6 KiB)`<br/>

# Kernel modules configuration
Required kernel modules are configured in recipe [usb-cdc-ncm-gadget-init5-start.bb ](https://github.com/majanko/meta-mcu-rec/blob/master/recipes/usb-cdc-ncm-gadget-init5-start/usb-cdc-ncm-gadget-init5-start.bb) used by ltenad2-mcu-cdc-ncm recipe and in kernel .append [configuration](https://github.com/majanko/meta-mcu-rec/blob/master/recipes/recipes-linux/linux-mainline_3.8.bbappend) file. In these files are configured USB CDC_NCM kernel modules, IP tables modules and required dependencies.

## USB kernel modules
To configure VLAN on vitual ethernet over USB is needed CDC_NCM module. The module depends on modules:
* cdc_subset
* cdc_ether
* usbnet

Physical location of modules on file system:
/lib/modules/3.8.13/kernel/drivers/net/usb/cdc_ncm.ko
/lib/modules/3.8.13/kernel/drivers/net/usb/cdc_subset.ko
/lib/modules/3.8.13/kernel/drivers/net/usb/cdc_ether.ko
/lib/modules/3.8.13/kernel/drivers/net/usb/usbnet.ko

## IP tables kernel modules
To configure IP tables packet forwarding are xt modules needed:
* xt_REDIRECT
* xt_tcpudp
* xt_nat

Physical location of modules on file system:
/lib/modules/3.8.13/kernel/net/netfilter/xt_REDIRECT.ko
/lib/modules/3.8.13/kernel/net/netfilter/xt_tcpudp.ko
/lib/modules/3.8.13/kernel/net/netfilter/xt_nat.ko

Rest of required and dependent modules should be present automatically to iptables compilation.

## Kernel module initialization
Inicialization is done by [mount-usb-gadget](https://github.com/majanko/meta-mcu-rec/blob/master/recipes/usb-cdc-ncm-gadget-init5-start/files/mount-usb-gadget) file. This file is placed to /etc/init.d/ directory and is executed during startup. In case of need initialization changes, please edit this file.

# Network settings
The specific network settings are required to establish communication between MCU and PC using this BeagleBone Black distribution.
* MCU is connected to BeagleBone Black through USB connector.
* PC is connected to BeagleBone Black through Ethernet connector.
* MCU and PC are just aliases in this case. In a fact, both of them can be any kind of devices with USB or ethernet interface. For instance two PC'c, two Raspberry's etc.

Becouse of packet forwarding, there have to be static IP addresses set on  MCU and PC side. Network mask is optional parameter in case of give internet access to BeagleBone Black from PC or MCU. In this case defaiul gateway on BeagleBone Black have to by set to PC IP address or MCU IP address.

## MCU network settings

Required static IP address: 192.168.140.217<br/>
Optional network mask: 255.255.255.252

## PC network settings

Required static IP address: 192.168.11.1<br/>
Optional network mask: 255.255.255.252

## BeagleBone network settings

Network settings on BeagleBone Blask are done the same way as the usb kernel module settings by [mount-usb-gadget](https://github.com/majanko/meta-mcu-rec/blob/master/recipes/usb-cdc-ncm-gadget-init5-start/files/mount-usb-gadget) file. This file is placed to /etc/init.d/ directory and is executed during startup. 
 
### Interface usb0
Required static IP address: 192.168.140.218<br/>
Optional network mask: 255.255.255.252

### Interface eth0
Required static IP address: 192.168.11.2<br/>
Optional network mask: 255.255.255.252

## BeagleBone packet forwarding
Packet forwarding rules are set for specified IP address and ports TCP/UDP ports: 23451, 451. If necessary additional rules can be added to rules record or existing rules can be changed. Existing forwarding rules are set by this commands:

Packet forwarding start:
`echo 1 > /proc/sys/net/ipv4/ip_forward`

Forward incomming TCP packets on eth0 interface to MCU:<br/>
`/usr/sbin/iptables -t nat -A PREROUTING -p tcp -d 192.168.11.2 --dport 23451 -j DNAT --to 192.168.140.217:451`

Forward incomming UDP packets on eth0 interface to MCU:<br/>
`/usr/sbin/iptables -t nat -A PREROUTING -p udp -d 192.168.11.2 --dport 23451 -j DNAT --to 192.168.140.217:451`

Forward incomming TCP packets on usb0 interface to PC:<br/>
`/usr/sbin/iptables -t nat -A PREROUTING -p udp -d 192.168.140.218 --dport 451 -j DNAT --to 192.168.1.1:23451`

Forward incomming UDP packets on usb0 interface to PC:<br/>
`/usr/sbin/iptables -t nat -A PREROUTING -p tcp -d 192.168.140.218 --dport 451 -j DNAT --to 192.168.1.1:23451`

To list statistics and active forward channels on running BeagleBoard Bone type command:<br/>
`/usr/sbin/iptables -t nat -L -n -v`

Output of command should look like this:<br/>
root@beaglebone:~# iptables -t nat -L -n -v<br/>
Chain PREROUTING (policy ACCEPT 1399 packets, 188K bytes)<br/>
&nbsp;pkts&nbsp;bytes&nbsp;target&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;prot&nbsp;opt&nbsp;in&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;out&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;source&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;destination<br/>
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;512&nbsp;DNAT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tcp&nbsp;&nbsp;--&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0.0.0/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.11.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tcp&nbsp;dpt:23451&nbsp;to:192.168.140.217:451
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;DNAT&nbsp;&nbsp;&nbsp;udp&nbsp;&nbsp;--&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0.0.0/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.11.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;udp&nbsp;dpt:23451&nbsp;to:192.168.140.217:451
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;DNAT&nbsp;&nbsp;&nbsp;udp&nbsp;&nbsp;--&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0.0.0/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.140.218&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;udp&nbsp;dpt:451&nbsp;to:192.168.1.1:23451
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;1024&nbsp;DNAT&nbsp;&nbsp;&nbsp;tcp&nbsp;&nbsp;--&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0.0.0/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.140.218&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tcp&nbsp;dpt:451&nbsp;to:192.168.1.1:23451