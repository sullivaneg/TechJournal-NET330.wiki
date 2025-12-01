# Objective
In this lab, we will be using Champlain and the CNCS labs as an example for implementing NAT.

<br>**Starter File:**<br>
<img width="1085" height="670" alt="image" src="https://github.com/user-attachments/assets/7294b1fd-cf6c-4e91-8d72-d1caa1ff3b2b" />

### Goals
1. Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided
2. Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)
  * Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)
  * Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table
  * Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is allowed (Skiff and Foster)
  * Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address
  * Use Lab 6-2 as a reference for the configuration
3. Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)
  * You want Internet users to be able to access your internal Public web server - but it is using a private address
  * Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server
  * Use Lab 6-1 as a reference

***
# Configure IP Addressing using Subnet Table
<img width="185" height="99" alt="Screenshot 2025-11-27 at 12 34 26 PM" src="https://github.com/user-attachments/assets/41006aed-8c0b-47a1-ab16-967a6f9ed6f1" />

<br>**IP Addresses**<br>
* Foster
  * PC1: 192.168.3.10
  * PC2: 192.168.3.11
* BT Server Net
  * Burlington Telecom Server: 153.104.18.2
* IDC
  * Server-PT Internal SRV: 192.168.7.2
  * Server-PT Pub Web SRV: 192.168.7.3
* Skiff
  * PC1: 192.168.1.10
  * PC2: 192.168.1.11

<br>**I labeled all my network interfaces and IP's for clarity**<br>
<img width="1020" height="659" alt="Screenshot 2025-11-27 at 1 20 01 PM" src="https://github.com/user-attachments/assets/944ffd3d-13a5-4485-87b2-af08cf99a187" />

# Configure PAT on **CC Border Router**
* Foster and Skiff PC's need to be able to ping the BT server
* [PAT Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Lab-6.2:-NAT-Configuration-(PAT))

### Define inside and outside on CC Border Router
* fa0/0 is the 192.168.100.1 interface which is the private IP space so the inside network<br>
```     
CC-Border(config)#interface fastEthernet 0/0
CC-Border(config-if)#ip nat inside
CC-Border(config-if)#exit
CC-Border(config)#interface fastEthernet 0/1
CC-Border(config-if)#ip nat outside
CC-Border(config-if)#exit
```
* ```ip route 0.0.0.0 0.0.0.0 219.93.144.2```

### Create an Address Pool 
We need to create an address pool for the Public IP addresses that the 192.168 PCs can use. I can't find a specific one we are supposed to use so I'm going to pick one from the Champlain Public Network -> 219.93.144.100<br>
* ```CC-Border(config)#ip nat pool champlain 219.93.144.100 219.93.144.100 netmask 255.255.255.0```

### Create an Access-List
Need to define which internal IP's can use the public IP. We have multiple subnets (Foster and Skiff) that need to access it.<br>
**Skiff**:<br>
* ```CC-Border(config)#access-list 1 permit 192.168.1.0 0.0.0.255```<br>
**Foster**:<br>
* ```CC-Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255```

### Assign Pool and Access Rule to Interface
* ```CC-Border(config)#ip nat inside source list 1 pool champlain overload```

### Test
* Ping BT server from PC's to generate NAT entries
* Show NAT Table ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Lab-6.2:-NAT-Configuration-(PAT)#ip-nat-table))<br>

<img width="436" height="69" alt="Screenshot 2025-11-27 at 4 11 54 PM" src="https://github.com/user-attachments/assets/1a9a71ef-497e-4484-b12a-f94ed7f7ca1f" />

# Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server
* ```ip nat inside source static 192.168.7.3 219.93.144.3```
* ```ip route 192.168.7.0 255.255.255.0 192.168.100.3```
* ```access-list 1 permit 192.168.7.0 0.0.0.255```

### Test

