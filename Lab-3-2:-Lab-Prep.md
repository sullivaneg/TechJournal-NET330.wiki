# Overview
We will be adding a DHCP server to the East-Core-Switch on the Mgmt VLAN (vlan 1).

To see the progress on this network so far see [[Lab 2.1: Subnet Design]]
***

# Lab Prep
1. Add a server to the left of the East-Core-Switch-01.      
    
<img width="619" height="445" alt="image" src="https://github.com/user-attachments/assets/1ad93218-8ae7-483e-ac5d-f2062df76a6b" />
    
2. Give the server an IP address and gateway from the Management VLAN address pool
* For my table this is 10.11.10.1-10.11.10.254
* Gateway is 10.11.10.1
* Server is 10.11.10.2 subnet mask 255.255.255.0

3. Configure East-Core-Switch FastEthernet0/3 as an access port on VLAN 1    
    
<img width="354" height="66" alt="image" src="https://github.com/user-attachments/assets/a4d63963-a48e-4c28-b5b5-d5b29bd70c6e" />    
   
4. Assign 10.11.10.1 to FastEthernet0/3 on East-Core-Switch 
* Make sure to do ```no shutdown```      
    
<img width="431" height="85" alt="image" src="https://github.com/user-attachments/assets/fb068ac5-c695-4cc2-ae03-d0e4e015a433" />
    
5. Connect Server Fa0/0 to East-Core Fa0/3.    
    
<img width="599" height="416" alt="image" src="https://github.com/user-attachments/assets/774dec66-b11c-4a13-a0c6-bb9f9c91789d" />
    
6. Verify that you can ping from the server to the router and to other IPs on the network 


<img width="1286" height="640" alt="Sullivan_Lab 3 2" src="https://github.com/user-attachments/assets/bbecbfd7-26a5-44de-a34e-1ca686beb1ea" />

