# Objective 
We will be using the guided Packet Tracer Activity to practice using standard and extended named access lists. 

*** 
# Instructions
## Slide 1 of 5
<img width="762" height="235" alt="Screenshot 2025-12-04 at 11 49 07 PM" src="https://github.com/user-attachments/assets/92cd471e-6825-4cfa-aa66-9dfabb090882" />

### Ping PC's to ensure connectivity 
Successful

## Slide 2 of 5 - Configuring a Standard ACL
<img width="764" height="360" alt="Screenshot 2025-12-04 at 11 48 09 PM" src="https://github.com/user-attachments/assets/919fe382-b81f-4b39-b0ff-2725e02281ed" />

### Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
1. ```enable``` -> ```conf t```
2. ```ip access-list standard STND-1```
3. ```deny 192.168.11.0 0.0.0.255```
4. ```permit any```
5. ``` copy run start```

### Apply the ACL STND-1 as a filter on packets entering R3 through Serial interface 0/0/0.
1. ```R3(config)#int ser 0/0/0```
2. ```ip access-group STND-1 in```

### Test the ACL
1. PC3 **shouldn't** be able to ping PC5
2. PC1 **should** be able to ping PC5<br>
<img width="668" height="106" alt="Screenshot 2025-12-05 at 12 06 05 AM" src="https://github.com/user-attachments/assets/ee4ed5a7-dcc9-4638-9cc4-373134cde4f2" />

## Slide 3 of 5 - Configuring an Extended ACL
<img width="1510" height="828" alt="Screenshot 2025-12-04 at 11 50 53 PM" src="https://github.com/user-attachments/assets/1f3d1edd-7659-4ee6-87d0-34ba73808334" />

### Block network 192.168.10.0/24 from reaching the Internet
On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1<br>
1. ```enable``` -> ```conf t```
2. ```ip access-list extended EXTEND-1```
3. ```deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1```
4. ```permit ip any any```
5. ```copy run start```

### Apply the ACL EXTEND-1 as a filter of outbound packets leaving R2 through Serial interface 0/0/0
1. ```int ser 0/0/0```
2. ```ip access-group EXTEND-1 out```
3. ```copy run start``` 

### Test the Extended ACL
1. Ping from PC-1 to 200.200.200.1 should **fail**
2. Ping from PC-1 to PC-5 should **succeed**
3. Ping from any other address to 200.200.200.1 should **succeed**<br>
<img width="359" height="334" alt="Screenshot 2025-12-05 at 12 22 51 AM" src="https://github.com/user-attachments/assets/ae5cc19f-6633-451d-a191-21cb9f20d42f" /><br>
From PC3:<br>
<img width="315" height="143" alt="Screenshot 2025-12-05 at 12 23 42 AM" src="https://github.com/user-attachments/assets/647ddcd6-40be-47b9-955e-efaf9ce66caf" />

## Slide 4 of 5 - **SKIP THIS STEP**
<img width="1510" height="723" alt="Screenshot 2025-12-04 at 11 51 25 PM" src="https://github.com/user-attachments/assets/da173604-9c7e-4354-9087-9caffc315cc3" />

## Slide 5 of 5
**Complete 2  out of 3 Additional Configurations (listed as Bonus Tasks in .pka) using Extended Access Lists on the appropriate router**<br>
<img width="1279" height="348" alt="Screenshot 2025-12-04 at 11 51 56 PM" src="https://github.com/user-attachments/assets/8275baeb-6624-4cc2-b0d4-25bab635a15b" />

### Task 3: Configure only Web access to the Web Server
1. Web Server is off the fa0/0 interface of R1
2. Create ACL
  * ```ip access-list extended WEBACL```
  * ```permit tcp host 200.200.200.1 host 192.168.20.201 eq 80```
  * Keep the default deny
3. Apply to Interface
  * ```int fa 0/0```
  * ```ip access-group WEBACL out```


