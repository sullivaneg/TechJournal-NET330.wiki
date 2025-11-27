# Objective
Configure Static NAT: From Canvas: "In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

Network Diagram: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2

<br>**Starter File:**<br>
<img width="561" height="270" alt="Screenshot 2025-11-27 at 11 12 21 AM" src="https://github.com/user-attachments/assets/9e94a895-cb49-4197-99a2-8d22ba0ad784" />

***
# Router Configuration
## Router Interfaces
### Router 1 (R1)
```    
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit

```

### Router 0 (R0)
```     
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit    
```

## Configure Routing
### R1
```R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1```

### R0
```R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2```

### Check Configuration
* 20.0.0.1 and 30.0.0.1 should succeed<br>
<img width="684" height="340" alt="Screenshot 2025-11-27 at 11 26 25 AM" src="https://github.com/user-attachments/assets/cf5c46c1-df15-4448-a83f-fb045b944997" /><br>
* 10.0.0.2 should fail<br>
<img width="323" height="90" alt="Screenshot 2025-11-27 at 11 30 28 AM" src="https://github.com/user-attachments/assets/36a55b01-b5da-4761-85b0-6408a81ec2e3" /><br>

## Configure Static NAT on R1
1. Define "Inside" and "Outside" on your NAT interfaces:<br>
```     
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
2. Create the Static Rule:<br>
```R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1```

***
## Successful access of the Web Server from 50.0.0.1

<img width="704" height="401" alt="Screenshot 2025-11-27 at 11 42 17 AM" src="https://github.com/user-attachments/assets/2ad720c7-1cc3-4f5f-9519-eeac4ef90f43" />



