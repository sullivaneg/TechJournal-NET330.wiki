# Overview
In this lab we are configuring OSPF for a small enterprise with 4 routers.<br>

**Starter File**:<br>
<img width="398" height="324" alt="image" src="https://github.com/user-attachments/assets/303e1da5-1d1c-42b1-8541-5212b593de09" /><br>

**Subnet Table (x is 11)**:<br>
<img width="623" height="211" alt="image" src="https://github.com/user-attachments/assets/149c141f-4ad9-4a55-bc8e-2c82fab47e8d" />

***
## Set Hostnames and IPs
1. Border Router: 
  * Hostname: Border-Router-Emma
  * Gig0/0 = 10.11.1.1 
    * Ping to Data Center Router -> Success
2. Data Center Router
  * Hostname: DataCenter-Router3-Emma
  * Gig0/2 = 10.11.1.2
    * Ping to border router -> Success
  * Gig0/1 = 10.11.1.33
    * Ping to West Router -> Success
  * Gig 0/0 = 10.11.1.22
    * Ping to East Router -> Success
3. West Router
  * Hostname: West-Router4-Emma
  * Gig0/0 = 10.11.1.34
    * Ping to Data Center Router -> Success
  * Gig0/1 = 10.11.40.1
4. East Router
  * Gig0/0 = 10.11.1.21
    * Ping to Data Center -> Success
  * Gig0/1 = 10.11.20.1
5. Workstations 
  * West PC = 10.11.40.10
  * East PC = 10.11.20.10
  * Both Pings to the router -> Success

* **NOTE**: At this point everything can only ping the router directly connected to it.

## Configure OSPF on all routers
### Cisco Commands 
* Create OSPF instance (```router ospf instance_number```)
* Tell it to advertise on Area 0 on all of its directly connected networks<br>
```#(config-router) network network_address wildcard_mask area 0```<br>

#### Border Router
<img width="392" height="79" alt="Screenshot 2025-12-01 at 4 57 36 PM" src="https://github.com/user-attachments/assets/19ff832f-a118-4af7-87b8-ce2de2e60041" />

#### Data Center Router
<img width="381" height="66" alt="Screenshot 2025-12-01 at 5 01 14 PM" src="https://github.com/user-attachments/assets/2cce0e11-312d-49f7-8f25-9ab27324b7ce" /><br>
<img width="361" height="19" alt="Screenshot 2025-12-01 at 5 01 38 PM" src="https://github.com/user-attachments/assets/bbda080b-4229-45b8-ae0a-762e9a9d7bfa" />

#### West Router
<img width="497" height="127" alt="Screenshot 2025-12-01 at 5 04 07 PM" src="https://github.com/user-attachments/assets/1adfe3de-45f4-49c3-afe9-3b19eb11ffbd" />

#### East Router
<img width="468" height="77" alt="Screenshot 2025-12-01 at 5 05 43 PM" src="https://github.com/user-attachments/assets/75789de7-b312-4af3-8467-ac934a9c5690" />

## Test
Ping Between East PC and West PC <br>
<img width="596" height="291" alt="Screenshot 2025-12-01 at 5 06 54 PM" src="https://github.com/user-attachments/assets/db3b8f41-82f3-4963-8c53-bf8466d9ae48" />

