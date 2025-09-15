# Overview
In this lab we are connecting and configuring VLANs on this start file:    

<img width="1304" height="574" alt="image" src="https://github.com/user-attachments/assets/e3797576-1711-40ff-830e-97a8b9bf4d32" />    

*** 

# Part 1: The Subnetting Table
    
<img width="643" height="181" alt="image" src="https://github.com/user-attachments/assets/2337019e-6c6c-499e-8cac-b00a8bde5e79" />
    
# Part 2: Building the network
   
## Step 1: Edge Configuration

### Step 1.1: Configuring Edge Switches
1. Add vlans to the databases => 100, 110 to all => 130 in East 02 only => 140 in West 02 only

```
(config)#vlan x
(config-vlan)#name <vlan name>
```

2. Configure ports for those VLANs on every switch
> * VLAN 100 (FacStaff) on ports 4-12 (all switches)
> * VLAN 110 (Student) on ports 13-20 (all switches) 
> * VLAN 130 (Lab1) on ports 21-24 (East-Edge-02 only)
> * VLAN 140 (Lab2) on ports 21-24 (West-Edge-02 only)

```
(config)interface range FastEthernet0/x-y
(config-if-range)switchport access vlan z
```
> i.e) for East-Edge-01
<img width="336" height="24" alt="image" src="https://github.com/user-attachments/assets/4180df74-8cdd-436f-ae9c-941ca7386a85" />

### Step 1.2: Configuring End User Devices
1. Using the IP Ranges set in the first part, configure the IPs for the end devices and add default gateways. 

### Step 1.3: Connect devices to Edge switch
1. Connect Devices with copper to the ports in their VLAN range
    
<img width="1363" height="435" alt="Screenshot 2025-09-15 at 10 19 35 AM" src="https://github.com/user-attachments/assets/dcdbba59-2d5e-4d29-91dc-3da31ca2846b" />
   
### Step 1.4: Verifying that Step 1 is done
(Note: I took these screenshots after the lab was complete so I was able to ping between VLANs on different switches)

1. Pinging all devices in the FacStaff VLAN + a random one outside of VLAN.    
     
<img width="850" height="374" alt="image" src="https://github.com/user-attachments/assets/e062a0ab-09c2-4c5a-92dc-3a5b8eee1973" />
   

2. Pinging all devices in the Student VLAN + a random one outside of VLAN.    
    
<img width="825" height="374" alt="image" src="https://github.com/user-attachments/assets/e7950028-6020-4811-bd5d-0a18b2b2d3e7" />
    
3. Pinging all devices in the Lab1 VLAN + a random one outside of VLAN.   
    
<img width="804" height="94" alt="image" src="https://github.com/user-attachments/assets/cc76ebbe-4c76-439a-aa81-bf42532c5407" />
    

## Step 2: Configure Trunking
1. Configure trunk ports for the Core switches 
* Add plans 100, 110, 130, and 140 to the vlan database on core switches
```
vlan x
name <name>
```
2. Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate VLANS
```
(config)#interface FastEthernet0/x
(config-if)#switchport mode trunk
(config-if)#switchport trunk allowed vlan add <vlan #>
```
3. Configure FastEthernet 0/1 as the trunk port for relevant VLANs on the edge switches

## Step 3: Connect Edge Switches to Core
* Using copper cross-over cables connect the trunk ports between edge and core switches

## Step 4: Enable Routing on EAST-Core Switch
1. Enable Routing on East-Core Switch
```
(config)#ip routing
```
2. Assign the router addresses from VLANS 100, 110, 130, 140 to East Core
```
(config)#interface vlan x
(config-if)ip address 10.11.x.x 255.x.x.x
```

ie).   
    
<img width="341" height="92" alt="image" src="https://github.com/user-attachments/assets/9c70e268-fa57-4336-a075-ca548965cc80" />   
   
3. Verification: Check if you can ping between two systems on different VLANs in EAST.     
    
<img width="958" height="138" alt="image" src="https://github.com/user-attachments/assets/8898862d-829f-4e97-8511-b04a6a2a7865" />
    
## Step 5: Configure East-West Trunk
1. Configure Gigabit Ethernet 0/1 on East and West Core switches as trunk ports
2. Copper Cross over cable them
3. Verification: You should be able to ping between all devices (done)

*** 
# Lab Journal Entry
## How to navigate different modes on a Cisco Switch/Router
* from ```Switch>``` ```enable``` gives you privileged access and brings you to ```Switch#```
* from ```Switch#``` ```conf t``` (or configure terminal) enters global configuration mode which allows you to execute commands and brings you to ```Switch(config)#```
* from ```Switch(config)#``` if you use an ```interface``` command such as ```interface FastEthernet0/1``` it will bring you to ```Switch(config-if)```
* ```exit``` will bring you back to the previous mode

## Commands to create VLANS on switch
See step 1.1.1

## Setting access and trunk ports on switch
### Trunk
See Step 2.2

### Access 
```
(config)#interface FastEthernet0/x
(config-if)#switchport mode access
(config-if)#switchport access vlan 100
```

## Configure interfaces in "ranges"
See step 1.1.2