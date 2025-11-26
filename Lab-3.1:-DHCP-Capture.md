# Overview
In this lab our goal is to use Wireshark to capture the traffic associated with renewing and releasing a DHCP IP. 

***
# Lab
### Mac
I have a Mac computer with a Kali VM but I wanted to challenge myself to do this lab in my Mac OS because why not?

## Releasing and Renewing IP
### Step 1: Figuring out interface name
* The internet said en0 for wired and en1 for Wifi but I checked both and my wifi seems to be under en1. 

<img width="508" height="89" alt="image" src="https://github.com/user-attachments/assets/81b78d71-de00-4a5d-a2b3-d89f5089ad3e" />.   

### Step 2: Releasing
* ```sudo ipconfig set en0 BOOTP```
    
<img width="521" height="33" alt="image" src="https://github.com/user-attachments/assets/34e372c8-e6ef-4528-9cbe-90f77f1ce7fd" />

### Step 3: Renewing
* ```sudo ipconfig set en0 DHCP```
    
<img width="515" height="45" alt="image" src="https://github.com/user-attachments/assets/6fc9280e-6707-4e99-9d52-78b5ff7e2e3b" />


