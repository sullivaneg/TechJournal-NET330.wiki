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


