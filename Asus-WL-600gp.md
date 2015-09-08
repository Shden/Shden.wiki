## OpenWRT
Backfire (10.03.1, r29592) installed.

## VLAN configuration

To map one of LANs to WLAN, /etc/config/network should be tweaked as below. This maps LAN4 as WAN:

```
config 'switch' 'eth1'
	option 'enable' '1'
	option 'enable_vlan' '1'
	option 'reset' '1'

config 'switch_vlan'
	option 'vlan' '0'
	option 'device' 'eth1'
	option 'ports' '0 1 2 5t'

config 'switch_vlan'
	option 'vlan' '1'
	option 'device' 'eth1'
	option 'ports' '3 5t'

config 'switch_port'
	option 'port' '3'
	option 'pvid' '1'

config 'interface' 'loopback'
	option 'ifname' 'lo'
	option 'proto' 'static'
	option 'ipaddr' '127.0.0.1'
	option 'netmask' '255.0.0.0'

config 'interface' 'lan'
	option 'type' 'bridge'
	option 'ifname' 'eth1.0'
	option 'proto' 'static'
	option 'netmask' '255.255.255.0'
	option 'nat' '1'
	option 'ipaddr' '192.168.1.200'

config 'interface' 'wan'
	option 'ifname' 'eth1.1'
	option 'proto' 'dhcp'
```