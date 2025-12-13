# Overview
For this final project, you will design a network for a hospital with a main campus and two remote community hospitals. 

You will also create an emulation of that network in Packet Tracer with a working configuration.

***
# Scenario
You have been contracted to design a network for a new medical center.  You have been provided with the following information:

## Facilities
* Main Campus Hospital:  
  * 3 buildings, East, Central, and West
  * Each of the 3 buildings has a distribution switch/router
  * The Data Center is in Central
  * A Border router on Central connects Main Campus to the Internet/ISP
  * A Core Switch in Central connects the Main Campus Distribution Routers and the Main Campus Border Router
* Community Hospital South
  * 1 Building
  * Has one multi-layer switch acting as a border and distribution router
  * Has edge switches
* Community Hospital North
  * 1 Building
  * Has one multi-layer switch acting as a border and distribution router
  * Has edge switches

***
# Subnetting
<img width="884" height="355" alt="Screenshot 2025-12-12 at 8 24 01 PM" src="https://github.com/user-attachments/assets/0d1ad0ce-1cb4-4d63-8161-fcf8da0e6d30" /><br> 

<img width="886" height="178" alt="Screenshot 2025-12-12 at 8 24 17 PM" src="https://github.com/user-attachments/assets/3d56b7ae-7c3e-4a49-902a-85d535be3065" /><br>

<img width="890" height="179" alt="Screenshot 2025-12-12 at 8 24 38 PM" src="https://github.com/user-attachments/assets/2f189b05-1bef-4b30-a51c-1eb024bcca3e" />

***

# Basic Network Structure

## Assigning Hostnames, IPs and Gateways
Everything in yellow needs to be done, everything in green has been assigned. <br>
<img width="887" height="535" alt="Screenshot 2025-12-12 at 9 18 13 PM" src="https://github.com/user-attachments/assets/3dd987f4-10a4-4b72-a915-06954b18cab9" />


# Configure Main Switch + Router
## Main Switch
1. Add all vlans to Vlan Database
2. Configure fa 0/2 to be a trunk port -> West Distribution
3. Configure fa 0/3 to be a trunk port -> Central Distribution
4. Configure fa 0/4 to be a trunk port -> East Distribution
5. Configure fa 0/1 to be a access port for backbone network-> Main Border
  * ```int range fa 0/1-4``` -> ```switchport mode trunk``` -> ```switchport trunk allowed vlan all```

## Router
1. Add all vlans to vlan Database
2. Configure Interfaces: 
  * ```interface g0/0```
  * ```Router(config-if)#ip address 152.16.10.1 255.255.255.0``` -> Wired to ISP Router
  * ```no shutdown```
  * ```interface g0/1```
  * ```ip address 172.16.10.254 255.255.255.0```

# Configure Distribution Switches
1. Enable Routing on all -> add gateways of last resort ```ip route 0.0.0.0 0.0.0.0 172.16.10.254```
2. Add VLANs to all
3. Configure Trunk ports on West Dist.
  * ```West-Distribution(config)#int range fa 0/1-2```
  * ```West-Distribution(config-if-range)#switchport trunk encapsulation dot1q```
  * ```West-Distribution(config-if-range)#switchport mode trunk```
  * ```Switchport trunk allowed vlan all```
4. Repeat step 3 for fa 0/1-3 in Central Dist.
5. Repeat step 3 for fa 0/1-2 on East Dist.
6. Add Vlan 7 interface to West Dist.
  * ```West-Distribution(config-if)#interface vlan 7```
  * ```West-Distribution(config-if)#ip address 172.16.12.1 255.255.255.0```
  * ```West-Distribution(config-if)#no shutdown```
7. Add vlan 6 interface to East Dist.
  * ```east-distribution(config-vlan)#int vlan 6```
  * ```east-distribution(config-if)#ip address 172.16.11.1 255.255.255.0```
  * ```east-distribution(config-if)#no shutdown```

### VLAN Routing - Central Distribution Switch
4. Interface vlan interfaces (except psych and counseling)
  * ```interface vlan 2```
  * ```ip address 172.16.0.1 255.255.252.0```
  * ```int vlan 3```
  * ```#ip address 172.16.4.1 255.255.252.0```
  * ```int vlan 4```
  * ```ip address 172.16.8.1 255.255.254.0```
  * ```int vlan 5```
  * ```ip address 172.16.10.1 255.255.255.0```
  * ```int vlan 8```
  * ```ip address 172.16.13.1 255.255.255.0```
  * ```int vlan 9```
  * ```ip address 172.16.14.1 255.255.255.0```
  * ```int vlan 10```
  * ```ip address 172.16.15.1 255.255.255.0```

<br><img width="730" height="512" alt="Screenshot 2025-12-12 at 10 21 13 PM" src="https://github.com/user-attachments/assets/0c0642be-2665-472c-b7db-ecf731460611" />

# Configure Edge Switches

1. Add vlans to databases
2. West Edge
  * Configure fa 0/1 as a trunk port for vlans 2,3,4,5
  * Configure fa 0/2 as access port for 7 (Counseling-West can ping West-Distribution)
  * configure fa 0/3 as an access port for 2
3. Main-Central-Edge
  * Configure fa 0/1 as a trunk port
  * Configure fa 0/2 as an access port for 2
4. Data Central Edge 
  * Configure fa 0/1 as a trunk port
  * configure fa 0/2 as an access port for vlan 8
5. East-Edge
  * Configure fa 0/1 as trunk port
  * Configure fa 0/2 as access port for vlan 6 (Psych-East can ping East-Distribution)

# Configuring Backbone Network
1. Central Distribution is already the gateway for vlan 5
2. Router has an access port to an interface with ip address 172.16.10.254 (in the vlan 5)
3. On East Dist.
  * ```interface vlan 5```
  * ```ip address 172.16.10.2 255.255.255.0```
  * ```no shutdown```
4. On West Dist. 
  * ```interface vlan 10```
  * ```ip address 172.16.10.3 255.255.255.0```
  * ```no shutdown```
5. Make sure all Dist switches have routes to the router - we set this earlier

# Enable OSPF
## Central Distribution
```     
Central-Distribution(config)#router ospf 1    
Central-Distribution(config-router)#router-id 1.1.1.1     
Central-Distribution(config-router)#network 172.16.0.0 0.0.255.255 area 0     
```

## West Distribution
```      
West-Distribution(config)#router ospf 1    
West-Distribution(config-router)#router-id 3.3.3.3    
West-Distribution(config-router)#network 172.16.0.0 0.0.255.255 area 0    
```

## East Distribution
```        
east-distribution(config)#router ospf 1    
east-distribution(config-router)#router-id 2.2.2.2    
east-distribution(config-router)#network 172.16.0.0 0.0.255.255 area 0          
```

# Enable ospf authentication
On all three:     
```     
West-Distribution(config-router)#interface vlan 5     
West-Distribution(config-if)#ip ospf authentication message-digest       
West-Distribution(config-if)#ip ospf message-digest-key 1 md5 NET330     
```


***
# Success
<img width="1309" height="574" alt="Screenshot 2025-12-12 at 10 56 52 PM" src="https://github.com/user-attachments/assets/cb8656c0-08f7-44f6-9789-b41407fb7d6e" /><br>

### Note: They were all successfully pinging, I think, before I saved the packet tracer file, so bug? Or I messed up somewhere
<img width="1473" height="591" alt="Screenshot 2025-12-12 at 10 58 12 PM" src="https://github.com/user-attachments/assets/6c39dd47-8e19-4615-b268-af02d02ca4bd" />


