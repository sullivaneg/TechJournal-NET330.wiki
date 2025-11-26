# Objective 
For this lab, I will design and build a small enterprise network (in Packet Tracer) for a community healthcare facility.

***

# Pre-Lab
1. Packet Tracer -> Options -> Preferences -> Miscellaneous (I have a Mac so: Top menu -> Cisco Packet Tracer -> Preferences -> Miscellaneous)
2. Set Auto File Backup Interval to 1 minute
3. Save workspace as NET-330-Lab-5-1-Emma
4. I'm using 10.18.0.0/8 because I'm doing this on my computer so I don't know the workstation number.

# Part 1: Design 
**Requirements:**<br>
* Create a table for your IP subnets that includes
  * Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges
* You need to include the following subnets:
  * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
  * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
  * "Visitor" VLAN used by patients and guests (300 IP's)
  * "Office" VLAN used for administrative staff (300 IP's)
  * "Counseling" VLAN used by mental health practice (150 IPs)