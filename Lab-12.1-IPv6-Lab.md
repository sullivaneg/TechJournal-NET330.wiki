# Overview
#### Goal: 
Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

#### Starter File
<img width="904" height="319" alt="Screenshot 2025-12-11 at 7 31 34 PM" src="https://github.com/user-attachments/assets/4a71f374-a128-47a2-9f87-06b79f0cbd7a" />

#### Guidelines
* 2620:E4:C000::/64 assigned prefix to Champlain College
* 2001:1890:139D::/64 assigned prefix to Middlebury College
* 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

***
# Configure Champlain College Router
1. Assign a General Prefix for the internal Champlain network.
  * From the config mode ```ipv6 general-prefix champ-pre 2620:E4:C000::/64```

2. Configure FastEthernet0/1 with an IP address using the named general prefix
  * ``` int fa 0/1```
  * ```CC-R(config-if)# ipv6 address 2620:E4:C000::1/64```
  * ```no shutdown```

3. Enable Ipv6 loacl routing
  * from global config mode -> ```ipv6 unicast-routing```

# Config Champlain Host using SLAAC
SLAAC uses Mac addresses and local routers prefix to auto-assign IP address. 
1. On Champlain Host enable auto-config under ipv6 configuration. 
2. Host should be able to ping 2620:e4:c000::1<br>
<img width="549" height="227" alt="Screenshot 2025-12-11 at 8 06 05 PM" src="https://github.com/user-attachments/assets/19e68b2e-528a-4ff4-af97-dd31c4fb388b" /><br>

# Repeat last two steps for Middlebury
1. Assign Middlebury Prefix -> ```MC-R(config)#ipv6 general-prefix middleb-pre 2001:1890:139D::/64```
2. Assign Ip address to fa 0/1
  * ```MC-R(config)#int fa 0/1```
  * ```MC-R(config-if)#ipv6 address 2001:1890:139D::1/64```
  * ```MC-R(config-if)#no shutdown```
3. From global config mode -> ```ipv6 unicast-routing```
4. On Host -> Enable Automatic, ping gateway<br>

<img width="596" height="281" alt="Screenshot 2025-12-11 at 8 13 51 PM" src="https://github.com/user-attachments/assets/99765715-bc01-4521-9c79-513f922985e0" /><br>

# Configure VTEL Router
1. Enable ipv6 unicast-routing
2. Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
  * ```VTEL-R(config-if)#ipv6 address 1800:2200:185::/64 eui-64```
  * ```no shutdown```
3. Check if an Ipv6 address is assigned -> ```show ipv6 interface brief```<br>
<img width="349" height="85" alt="Screenshot 2025-12-11 at 8 20 19 PM" src="https://github.com/user-attachments/assets/2a22338d-14ae-473b-8f47-17d3b7377277" /><br>

# Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses
1. On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:
  * ```ipv6 address autoconfig``` -> ```no shutdown```

# Configure Ipv6 RIP so that Routes are Broadcast
1. Enable rip on both interfaces 
  * ```CC-R(config)#int fa 0/0```
  * ```CC-R(config-if)#ipv6 rip process1 enable```
  * ```CC-R(config-if)#interface fa0/1```
  * ```C-R(config-if)#ipv6 rip process enable```
2. On VTEL
  * ```