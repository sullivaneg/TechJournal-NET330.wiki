# Objective
To build the following network in Packet Tracer:     

<img width="645" height="395" alt="image" src="https://github.com/user-attachments/assets/44868675-1a4c-424e-b9a7-3efe09fa7cf5" />     

 Using the following VLAN assignments:     
    
<img width="571" height="137" alt="image" src="https://github.com/user-attachments/assets/8b820254-21ef-414e-95d5-4ce61fa4f044" />    
<img width="576" height="220" alt="image" src="https://github.com/user-attachments/assets/f29e7eb5-5a4d-4e25-acb1-128b6203ba83" />

***
# Lab
## Layout
<img width="1050" height="500" alt="Screenshot 2025-11-07 at 1 21 53 PM" src="https://github.com/user-attachments/assets/5fe790bf-c7df-4513-8907-9797a2d8336d" />
* NOTE: In this screenshot I used 3650-24PS MLS, I switched them to 3560-24PS for the rest of the steps.

## Configuring Central MLS
> Hostname: Central-MLS

### Needs layer 3 - Cisco Commands
1. Open CLI -> ```enable``` -> ```conf t```
2. ```ip routing```

### Define appropriate VLANs from CLI (For all switches)
> **Cisco Commands:**
> from Switch(config)#```vlan x```
> ```Name <name>```

> **West MLS**
> * West Clinic
> * West Admin

> **Central MLS**
> * All

> **East MLS**
> * East Clinic
> * East Admin

### Create VLAN interfaces to act as the default gateway for area VLANS
> **Cisco Commands:**
> from Switch(config)# ```interface vlan x```
> ```ip address x.x.x.x 255.x.x.x```

**INTERFACES**
*   



