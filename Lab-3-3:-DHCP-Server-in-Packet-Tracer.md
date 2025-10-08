# Overview
We're going to be enabling DHCP for the network we designed in [[Lab 2.1 - Subnet Design]]. 

***

1. Enable DHCP under services on the DHCP-01 Server
<img width="660" height="303" alt="Screenshot 2025-10-07 at 3 26 06 PM" src="https://github.com/user-attachments/assets/85371cc7-fef8-452f-b01f-07b962ef9610" />

2. Change the Start Address of serverPool to 100 in the last octet
<img width="524" height="190" alt="Screenshot 2025-10-07 at 9 27 45 PM" src="https://github.com/user-attachments/assets/d97a9bb6-ad37-47e5-8477-293476f40fcb" />

3. Add pools for all our subnets
<img width="738" height="207" alt="Screenshot 2025-10-07 at 9 36 38 PM" src="https://github.com/user-attachments/assets/aac99083-ba6c-4aac-83e8-51a4b55e3cd0" />

4. Test DHCP
- Connect a Workstation to Fa0/4 and you should get a DHCP assignment from the Vlan1 serverPool

<img width="522" height="186" alt="Screenshot 2025-10-07 at 9 39 11 PM" src="https://github.com/user-attachments/assets/b079c6cc-5947-45cf-bf69-074774185854" />

5. Tell the router about the DHCP server
```(config)# interface vlan x```
```(config-if)# ip helper-address 10.11.10.2```

6. Configure clients to use DHCP

You will need to set up DHCP in future labs so it is important to record the steps in your Tech Journal

Create an entry for "DHCP in Packet Tracer" and include the steps and commands you need to set it up such as:


#TECH JOURNAL - TO DO
How to create pools
Working with serverPool
Assigning ip helper addresses
Any issues you encountered
Tech Journal does not need to be submitted this week but will be checked and graded in the future so please update!

