Welcome to the subT wiki!

# Rocket

## Setup
### Flash
- [ ] Once the Rocket Basestation is connected as directed in the Quick Start Guide, assign an address to the connected computer NIC in the 192.168.1.0/24 range.
`$ sudo ifconfig <interface> 192.168.1.1 netmask 255.255.255.0 up`
- [ ] Open browser and navigate to https://192.168.1.20 
- [ ] To Enter 
  - [ ] Username: `ubnt` 
  - [ ] Password: `ubnt`
  - [ ] Agree to the conditions
  - [ ] Click Login
- [ ] Upload Roll-back firmware [^1]
  - [ ] Under tabs click 'SYSTEM'
  - [ ] Click Browse
  - [ ] Browse to [firmware for M900 or M2](../blob/master/XM-v5.5.6.bin)  
  - [ ] Click Open then Upload
  - [ ] After the refresh click Update
  - [ ] When the device reboots log back in and click 'SYSTEM'
  - [ ] Upload the [new firmware](../blob/master/bbhn-3.1.0-ar71xx-generic-ubnt-rocket-m-squashfs-factory.bin) and click Update as before
- [ ] When the Basestation comes back up refresh the IP address of the connected computer and check the address
  - [ ] `sudo dhclient <interface>` 
  - [ ] `ifconfig`
- [ ] Open an browser and connect to one address below the given IP address on port 8080
  - [ ] `http://X.X.X.X:8080`
  - [ ] Reset the password under Setup and the device will restart again
- [ ] Follow the same steps to get a new IP address and connect to the OLSR interface

### Configuration
#### The gateway setup for the M2
##### Setup page  
WAN  
Protocol Static  
IP Address 192.168.1.204  
Netmask 255.255.255.0  
Gateway 192.168.1.1  
DNS 1 8.8.8.8  
DNS 2 8.8.4.4  
##### M2 Routing Table
`# route -n`  
`Kernel IP routing table`  
`Destination     Gateway         Genmask         Flags Metric Ref    Use Iface`  
`0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0        0 eth0.1`  
`10.0.0.0        0.0.0.0         255.0.0.0       U     0      0        0 wlan0`  
`10.0.0.0        0.0.0.0         255.0.0.0       U     0      0        0 eth0.2`  
`10.26.104.152   0.0.0.0         255.255.255.252 U     0      0        0 eth0`  
`192.168.1.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0.1`  
##### Switch Config  
interface FastEthernet0/3  
 switchport trunk encapsulation dot1q  
 switchport trunk native vlan 2  
 switchport mode trunk  

## Frequencies
### RocketM900 902 - 928 MHz
### RocketM2 2402 - 2462 MHz
### RockerM5 5170 - 5875 MHz
Currently the M5 have the XW line of firmware and cannot be upgraded to the bbhn network. They will act as wifi repeaters.

[^1]: Notice: There is a serious risk to certain Ubiquiti hardware when used with software not written to match their new boot loader. The issue occurs when recent Ubiquiti devices with a new bootloader version are used with firmware not specifically modified for this change. OpenWRT is the original software for Broadband-Hamnet software designed for Ubiquiti products. At present, the issue is under investigation. To prevent unrecoverable damage to your Ubiquiti devices, we STRONGLY recommend waiting until the limits, methods to avoid the risk and specific steps are posted. If you purchase new UBNT gear, and it has 5.6 version firmware, you will need to flash it to older 5.5 UBNT firmware FIRST, and then load our firmware. Further details of the actual issue are here: http://wiki.openwrt.org/toh/ubiquiti/airmaxm 