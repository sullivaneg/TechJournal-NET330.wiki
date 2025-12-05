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

### Task 1: Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.
1. ```enable``` -> ```conf t```
2. ```R1(config)#ip access-list extended TASK1```
3. ```R1(config-ext-nacl)#deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210```
4. ```R1(config-ext-nacl)#permit ip any any```
5. ```R1(config-ext-nacl)#exit```
6. ```R1(config)#int fa 0/0```
7. ```R1(config-if)#ip access-group TASK1 out```
8. ```copy run start```

#### Troubleshooting
I was tired and I accidentally tried pinging .201 not .210 so when it worked I thought I messed something up, so I went back and deleted my deny statement and then rewrote it when I realized I had pinged the wrong server. But then my ping was working on the right server so I realized that now my order was wrong so I deleted the permit ip any any that was at the top and readded it and it fixed it!

#### Test: 
* Ping should fail from ISP but be successful from somewhere else
<img width="668" height="116" alt="Screenshot 2025-12-05 at 12 54 55 AM" src="https://github.com/user-attachments/assets/b0ff4e3e-3ec7-4eeb-8bdc-e90446cbf054" />

### Task 2: Configure only Mail access to the Mail Server (192.168.20.200)
1. ```enable``` -> ```conf t```
2. ```ip access-list extended TASK2```
3. ```permit tcp any host 192.168.20.200 eq 25```
4. Keep default denial
5. ```int fa 0/0```
6. ```ip access-group TASK2 out```
7. ```copy run start```

#### Test 
* Go to PC command line
* Telnet 192.168.20.200 25
* Will show "Trying 192.168.20.200...Open" if port is open
* Ctrl and the "]" key will cancel telnet
* ping should fail<br>

<img width="341" height="135" alt="Screenshot 2025-12-05 at 1 06 35 AM" src="https://github.com/user-attachments/assets/f9adf1d5-8993-4f84-b01a-6810c09f3460" /><br>

<img width="427" height="246" alt="Screenshot 2025-12-05 at 1 07 21 AM" src="https://github.com/user-attachments/assets/0304f574-ea9d-474f-be93-f383a5ebb757" />

### Show access-lists
<img width="384" height="83" alt="Screenshot 2025-12-05 at 1 00 30 AM" src="https://github.com/user-attachments/assets/40b115b4-56fe-41f5-9a05-c64ee7027de9" />
