# Objective 
For this lab, I will design and build a small enterprise network (in Packet Tracer) for a community healthcare facility.

***

# Pre-Lab
1. Packet Tracer -> Options -> Preferences -> Miscellaneous (I have a Mac so: Top menu -> Cisco Packet Tracer -> Preferences -> Miscellaneous)
2. Set Auto File Backup Interval to 1 minute
3. Save workspace as NET-330-Lab-5-1-Emma
4. I'm using 10.18.0.0/8 because I'm doing this on my computer so I don't know the workstation number.

# Part 1: Design 
**Requirements:**<br>
* Create a table for your IP subnets that includes
  * Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges
* You need to include the following subnets:
  * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
  * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
  * "Visitor" VLAN used by patients and guests (300 IP's)
  * "Office" VLAN used for administrative staff (300 IP's)
  * "Counseling" VLAN used by mental health practice (150 IPs)     
     
<img width="1125" height="185" alt="Screenshot 2025-11-26 at 4 25 41 PM" src="https://github.com/user-attachments/assets/53f2f833-04f3-4f47-8692-7a01219a7d58" />

# Part 2: Design the Network in Packet Tracer
**Requirements:**<br>
* Create Border/Distribution, Core, and Edge boundaries
* NOTE: we will be using 1 Distribution area in this lab for simplicity - and the single Distribution Switch/Router is also the Border Router
* Edge: North Wing switch, South Wing switch, and Counseling Center switch (South Wing): 
  * use 2960's
* Core: North-Core, South-Core, and Data-Center-Core switches 
  * use 2960's
  * Add 2 servers to the core - one will be for DNS and one for DHCP
* Border/Distribution: Hospital Router (Use 3560 Multilayer Switch)      
    
<img width="1149" height="443" alt="Screenshot 2025-11-26 at 5 20 52 PM" src="https://github.com/user-attachments/assets/265adb48-c514-444e-97eb-090abf04477c" />    
   
# Part 3: Build
## Configure Hospital Router
1. Enable Router -> enable -> conf t ->```ip routing```
2. Add VLAN to Router ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Alternative-Lab-4.1:-Small-Enterprise-Lab#define-appropriate-vlans-from-cli-for-all-switches))
3. Add IP addresses to VLAN interfaces ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Alternative-Lab-4.1:-Small-Enterprise-Lab#define-appropriate-vlans-from-cli))
> **INTERFACES**
> * VLAN 100: ip address 10.18.0.1 255.255.254.0
> * VLAN 120: ip address 10.18.2.1 255.255.254.0
> * VLAN 200: ip address 10.18.4.1 255.255.254.0
> * VLAN 300: ip address 10.18.6.1 255.255.255.0
> * VLAN 1: ip address 10.18.7.1 255.255.255.0 (```no shutdown```)     
     
> <img width="733" height="79" alt="Screenshot 2025-11-26 at 5 46 03 PM" src="https://github.com/user-attachments/assets/128ab451-82a4-4310-8848-ab75fd8d62fc" /><br>
4. Configure Trunk Ports to connect to core switches (make sure to enable encapsulation) ([Tech Journal Entry for Encapsulation and Trunk Ports](https://github.com/sullivaneg/TechJournal-NET330/wiki/Alternative-Lab-4.1:-Small-Enterprise-Lab#configuring-trunk-ports)
> Fa0/1 to North Core Switch (Add VLANs clinic, visitor, office)
> Fa0/2 to South Core Switch (Add VLANs clinic, visitor, office)
> Fa0/3 to Data Center Core (Add VLAN 1)<br>

## Configure North-Core Switch (Copy to South later)
1. Add VLANs (100,120,200)
2. Configure Trunk Ports for router and edge switch -> Fa0/1(router), Fa0/2(North Wing Switch)

## Configure North Wing Edge Switch (Copy to South later)
1. Assign a trunk port for connecting to the core switch (fa0/1)
2. Assign 6 ports to Clinic ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Alternative-Lab-4.1:-Small-Enterprise-Lab#define-appropriate-vlans)) (fa0/5-10)
3. Assign 4 ports to Visitor (fa0/11-14)
4. Assign 6 ports to Office (fa0/15-20)

## Configure Data-Center-Core Switch
1. Only uses VLAN 1
2. Connect Data-Center-Core to Router (no trunk port needed)

## Configure DHCP Server
1. Assign DHCP server to address 10.18.7.2
2. Create DHCP pools for the client VLANs
> * Turn DHCP Service "On" in the PT services window
> <img width="498" height="204" alt="Screenshot 2025-11-27 at 12 46 51 AM" src="https://github.com/user-attachments/assets/491b92a8-94f1-426a-9983-b0281f7118a8" /> <br>
3. Connect server to Data Center Core Switch
4. Get DHCP working
> * Enable helper-address for router interfaces ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Lab-3.3:-DHCP-Server-in-Packet-Tracer))
> * Enable on every interface on the hospital-router
> * Test a PC connection
> <img width="744" height="294" alt="Screenshot 2025-11-27 at 1 17 12 AM" src="https://github.com/user-attachments/assets/08c2b955-2b43-40e1-992d-bbae3feaf5f5" /><br>

## **BONUS:** Configure South Core and Edge Switches
* Same as North Core and Edge but South Core and counseling edge will get counseling VLAN as well
* Configure Trunk ports the same with an extra for the counseling center switch
> * fa0/1 -> Router: allow vlans 100,120,200,300
> * fa0/2 -> South-Wing: allow vlans 100,120,200
> * fa0/3 -> counseling: allow vlan 1, 300
* South Edge: Assign 6 ports to Clinic, Assign 4 ports to Visitor, Assign 6 ports to Office

## **BONUS:** Configure Counseling Center Edge Switch
* Add VLANs 300
* Assign ranges
* Add trunk port

## Configure DNS
* Assign IP to DNS Server<br>
<img width="361" height="101" alt="Screenshot 2025-11-27 at 1 54 54 AM" src="https://github.com/user-attachments/assets/fce9b17c-242e-473d-beac-1b1ffe08ff96" /><br>
* Connect to Data Center Core (fa0/3)
* Enable DNS Service
* Create A Records for both servers<br>
<img width="533" height="307" alt="Screenshot 2025-11-27 at 1 59 55 AM" src="https://github.com/user-attachments/assets/47189710-3eda-4173-8621-662facea09be" /><br>
* Update DHCP server<br>
<img width="503" height="205" alt="Screenshot 2025-11-27 at 2 02 44 AM" src="https://github.com/user-attachments/assets/3501bb9b-c184-4e00-9203-05c7b6d54070" /><br>
* Renew PC leases so DNS gets updated
* Make sure clients can resolve server IPs
<br><img width="680" height="440" alt="Screenshot 2025-11-27 at 2 08 28 AM" src="https://github.com/user-attachments/assets/6fb296a8-04fc-42fb-80bb-05ed61edf36c" />

## **BONUS**: Add Web Server
1. Configure the Server<br>
<img width="702" height="280" alt="Screenshot 2025-11-27 at 2 21 18 AM" src="https://github.com/user-attachments/assets/e70112c5-f824-40ff-be6c-a3ff1694e88d" /><br>
2. Add DNS Record<br>
<img width="478" height="115" alt="Screenshot 2025-11-27 at 2 22 14 AM" src="https://github.com/user-attachments/assets/11598d37-94f6-427d-8e67-8081ee2b062d" /><br>
3. HTTP is turned on -> Edit Index file
4. Access the webpage by hostname on a pc<br>
<img width="703" height="344" alt="image" src="https://github.com/user-attachments/assets/e28a78db-1df5-4353-95de-2ea97246f2db" />

***
# Finished Topology
<img width="1161" height="526" alt="Screenshot 2025-11-27 at 2 27 26 AM" src="https://github.com/user-attachments/assets/10a70e79-01bd-43aa-b745-cb2248ce7b7e" />


