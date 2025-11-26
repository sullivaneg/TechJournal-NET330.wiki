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
     
<img width="733" height="79" alt="Screenshot 2025-11-26 at 5 46 03 PM" src="https://github.com/user-attachments/assets/128ab451-82a4-4310-8848-ab75fd8d62fc" /><br>
4. 


