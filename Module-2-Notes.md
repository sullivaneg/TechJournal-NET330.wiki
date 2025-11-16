# Week 2: Module 2: Subnetting VLANS & Cisco Commands

Review
<img width="495" height="361" alt="Screenshot 2025-11-15 at 8 56 25 PM" src="https://github.com/user-attachments/assets/58ad1a46-5fde-4ddb-b11a-f6334430fbc5" />

* Classless routing allows all 0's and all 1s in a subnet id
    * subnet ID with n bits can support 2n different subnets

* Cisco IOS
    * Two versions of the config file
        * Startup-config: This is the last version that was saved. If the router/switch was restarted, this is
the config that would load
        * Running-config: This is the version of the config currently running in memory. It has all of the
config changes made at the command line since it was last saved.
    * To save running-config: 
        * ```copy running-config startup-config```
        * ```copy run start```

* CIOS Command Modes
  * User EXEC Mode: Basic monitoring and status commands
  * ```router>```
    * Privileged EXEC Mode: Administrative Access (think root)
    * ```router>#```
      * Global Config Mode: Device-wide configuration settings
      * ```router(config)#```
        * Interface Config Mode: Configure interface settings
        * ```router(config-if)#

