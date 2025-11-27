# Objective
From Canvas: "For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address"

<br>**Starter File:**<br>
<img width="474" height="307" alt="Screenshot 2025-11-27 at 11 48 40 AM" src="https://github.com/user-attachments/assets/6fd3d17b-bf03-4fa5-b0b8-0eaf91b2e3d7" /><br>
* Our internal network is using the 192.168.0.0 network and we have one public ip addresses to use- 30.0.0.120.
* **Router 1** is faint to be the NAT device

***
# Router Configuration
## Router Interfaces
[Tech Journal Entry](https://github.com/sullivaneg/TechJournal-NET330/wiki/Lab-6.1:-NAT-Configuration-(Static-NAT)#router-interfaces)<br>
* **Router 1:** FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8
* **Router 2:** FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

<br>**Router 1 (R1)**<br>
<img width="431" height="297" alt="Screenshot 2025-11-27 at 11 58 23 AM" src="https://github.com/user-attachments/assets/3442805a-1896-42b6-b08d-cfe757402faf" /> <br>
<img width="417" height="68" alt="Screenshot 2025-11-27 at 11 59 33 AM" src="https://github.com/user-attachments/assets/7e57361d-44ba-49c6-9a9d-8e0184d0be35" /><br>

<br>**Router 2 (R2)**<br>

<img width="430" height="229" alt="Screenshot 2025-11-27 at 12 02 12 PM" src="https://github.com/user-attachments/assets/eb3e9b68-bd25-47e0-91eb-00873049c986" /><br>
<img width="407" height="70" alt="Screenshot 2025-11-27 at 12 03 02 PM" src="https://github.com/user-attachments/assets/eb7f8119-0569-4dc8-a8b0-3519fe00e59a" />

## Configure Routing
### Router 1
* Set Gateway of Last Resort to Router 2
* ```ip route 0.0.0.0 0.0.0.0 30.0.0.2```

## Configure PAT on Router 1
1. Define "Inside" and "Outside" interfaces ([Tech Journal Entry (Step 1)](https://github.com/sullivaneg/TechJournal-NET330/wiki/Lab-6.1:-NAT-Configuration-(Static-NAT)#configure-static-nat-on-r1)
> * Inside -> fa0/0, Outside -> se0/0/0
2. Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)
> * ```R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0```
3. Create an access-list that defines which internal IP's can use the Public IP pool test
> * ```R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255``` (Wildcard subnet mask)
4. "Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients."
> * ```R1(config)#ip nat inside source list 1 pool test overload```

## Test
PC's should now be able to access the web server from 20.0.0.2 <br>
<img width="700" height="394" alt="Screenshot 2025-11-27 at 12 20 50 PM" src="https://github.com/user-attachments/assets/d66de45e-43a5-47d7-ad31-628ed86011dc" />

## IP NAT Table
* Cisco Command: ```R1#show ip nat translations```
* Note -> Entries get added as each PC tried to access the Web Server
<img width="408" height="93" alt="Screenshot 2025-11-27 at 12 23 30 PM" src="https://github.com/user-attachments/assets/0fba29e4-53cd-4389-b348-2112743d1cd0" />

