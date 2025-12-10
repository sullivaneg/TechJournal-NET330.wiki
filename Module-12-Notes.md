# IPv6
## Why IPv6?
* Not enough IPs
* More features
  * A mechanism for carrying real-time traffic to avoid route changes
  * Ability to work with multiple peer servers
  * Provide capability for using shared resources
* Networking professionals argue that internet communication follows an hourglass model and that IP lies at the position where the hourglass is thin

<img width="398" height="404" alt="Screenshot 2025-12-10 at 12 03 55 AM" src="https://github.com/user-attachments/assets/e4b895be-d422-4f26-a04e-8fd0238d0308" />

## IPv6 vs IPv4
* Both are connectionless
* IPv6 packets still self-destruct after crossing a certain number of routers
* Address Size: IPv4 uses 32 bits, IPv6 uses 128 bits
* Header Format: Almost every field in the header has been changed from v4 to v6
  * Rather than include fields in the standard header to handle any specific issue that might occur, IPv6 uses a standard header and deals with any optional IP data via extension headers.
* IPv6 header is 40 bytes long (constant format, fixed size) -> reduced processing time<br>
<img width="590" height="392" alt="Screenshot 2025-12-10 at 12 06 26 AM" src="https://github.com/user-attachments/assets/5f9b56a0-7cab-4ff2-a057-d9aeecd1e83f" /><br>
* IPv6 doesn't have a special address for broadcasting<br>
<img width="590" height="377" alt="Screenshot 2025-12-10 at 12 07 24 AM" src="https://github.com/user-attachments/assets/836eda7e-4721-4312-9c6e-f860422a8ec2" /><br>

## Ipv6 Notation
* Colon hexadecimal notation. Each group of 16 bits is written in hexadecimal, with a colon separating each group
* Shortening options:
  * Leading zeros can be omitted from each group.
    * Old: 3ffe:1900:4545:0003:0200:f8ff:fe21:67cf
    * New: 3ffe:1900:4545:3:200:f8ff:fe21:67cf
  * A double colon (::) can be used once in an address to replace multiple fields of zeros. This is known as Zero Compression. (can only be used once)
    * Old: fe80:0:0:0:200:f8ff:fe21:67cf
    * New: fe80::200:f8ff:fe21:67cf

## Ipv6 Subnetting
* 64 bit network prefix used for routing
  * 48 bits for Routing Prefix (16 for subnetting)
* 64 bit interface identifier used to identify a host
 
<img width="828" height="60" alt="Screenshot 2025-12-10 at 12 10 40 AM" src="https://github.com/user-attachments/assets/bbfbd46d-f0fd-42b9-9d7b-e70917641d1c" />

* CIDR is preferred for notation
* IPv6 addresses use 128 bits to represent an address which includes bits to be used for subnetting. The second half of the address (least significant 64 bits) is always used for hosts only. Therefore, there is no compromise if we subnet the network.
* 16 bits of subnet is equivalent to IPv4’s Class B Network. Using these subnet bits, an organization can have another 65 thousands of subnets which is by far, more than enough.
* Can further subnet the network beyond 16 bits of Subnet ID, by borrowing host bits; but it is recommended that 64 bits should always be used for hosts addresses because auto-configuration requires 64 bits.
* IPv6 subnetting works on the same concept as Variable Length Subnet Masking in IPv4.

## Address Format and Allocations

