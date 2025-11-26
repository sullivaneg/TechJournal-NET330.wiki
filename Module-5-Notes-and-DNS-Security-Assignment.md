# Week 5 Notes
## The Domain Name System
<img width="741" height="299" alt="Screenshot 2025-11-26 at 2 11 34 PM" src="https://github.com/user-attachments/assets/aa06ce5b-5a70-417a-b603-e3f6d548453b" />
    
### DNS Hierarchy
* Root DNS Servers
  * The Top of the hierarchy -> authoritative name servers that serve a DNS root zone
  * 13 named authorities but are a network of hundreds of servers
* Top-Level Domain (TLD) Servers
  * Responsible for domains like .com, .net, .org, etc.
* Authoritative Name Servers
  * Servers that actually provide the answer for a query about a specific name in a zone /domain. 

### DNS Resolution Techniques
* **Iterative**
  * Client sends iterative request to a name server -> the server responds the name of another server that has the information
* **Recursive**
  * A client sends a request to a server -> server sends iterative request to other servers to find the necessary records -> then returns the answer to the client
  * Not all servers support recursion
  * Local DNS servers will likely only support recursion for clients on it's local network for security and performance

### DNS
* Authoritative Name Servers contain "records" for the domains they cover -> Resource Records (RR)
* RR: Contain the name-resolution information including:
  * Name (Fully qualified domain name (FQDN))
  * Type (Type of record)
  * TTL (Time in seconds that the answer can be cached)
  * Value (What the FQDN resolves to - either an IP or another FQDN)
* Resource Record types:
  * Type = A -> Name is the hostname, value is the **IP address** (hostname to IP address mapping)
  * Type = NS -> Name is the domain (i.e Champlain.edu), value is the **hostname for the authoritative name server for this domain** (routing function for queries)
  * Type = CNAME -> Name is the alias name (www.champlain.com), value is the **canonical name** (i.e servereast.backup2.amazoneast.com) (Just provides canonical name when requested)
  * Type = MX -> Name is domain name, value is the **name of the mail server** in that domain
* DNS Caching
  * DNS Records have a time to live value in seconds and thats how long the server caches that record
  * Admins have to plan TTLs strategically, to balance query volume to server (long TTL) and quicker propagation if a record changes like gets a new IP address (shorter TTL)

### DNS Considerations for Network Design
* Recursion
* Internal and External Views
* Load-Balancing
* Redundancy
* Disaster Planning

***

## Assignment #4: DNS Security Assignment
**Research the difference between recursive and iterative DNS queries. In a few sentences, describe the distinction**<br>

<br>In a recursive lookup a DNS server or DNS resolver queries the other DNS servers until it can return an IP address to the resolver to give to the host. In an iterative lookup each DNS server responds directly to the host with either an IP or the address for another DNS server to ask (8). Basically if I have a question about an exam and Professor Ginter knows the answer, if I was asking recursively I would ask Rune and they would ask Laura and then ask Luc and then Professor Ginter and then he would tell Rune the answer and Rune would tell me the answer to my question. If I was asking iteratively I would ask Rune and they would tell me to ask Laura and tell me where she is, and I would ask Laura and she would tell me to ask Luc and tell me where he is, and I would ask Luc and he would tell me to ask Professor Ginter and tell me where he is and then Professor Ginter would answer my question directly.<br>

<br>**What type of attack can occur as a result of enabling DNS recursion on a DNS server for ANY client on the Internet. Explain how the attack works and provide a reference to where you found information about the type of attack.  Be sure the site where you learn the attack from is reputable.**<br> 

<br>The attack that can occur is a type of DDoS attack called an Amplification attack. If you allow recursion on a DNS server for any client, an attacker can send large amounts of spoofed requests to a DNS server that allows recursion with the address being a victim’s address. The server processes the requests and returns the DNS replies to the victim and floods the system with DNS response traffic. It’s also hard to prevent these attacks since the data is coming from a legitimate source (6) (5). <br>

<br>**Describe in a few sentences how recursion should be configured on an organization's DNS server (the DNS server that hosts the organization's records as well as provide lookup service to the organization's local users.)**<br>

<br>To configure an organization’s DNS server you should only enable recursive queries for trusted internal users. This allows your local users to be able to query but not anyone outside the organization. You can also configure forwarders to forward DNS requests from the local server to a recursive server (4) (1).<br>

<br>**Research "DNS Views". In a paragraph, describe how they work and the benefits they provide.**<br>

<br>DNS views allow DNS servers to show different DNS records for the same queries depending on who is requesting the data. For example you could configure Champlain’s DNS server so that if you request champlain.edu as an external user you get the public IP but if you request it on the champlain network it brings you to a private IP for an internal site. How it works is that when the DNS server gets a query, it looks at the source IP address and resolves the query based on the view associated with that IP (2). A benefit of using views is that it prevents you from leaking internal domain names or IPs to external sources.<br>

<img width="641" height="266" alt="Screenshot 2025-11-26 at 2 44 30 PM" src="https://github.com/user-attachments/assets/b0a76bd5-e8d8-46f0-b984-6a04454322a2" /><br>(2)<br>

<br>**Research IP Address Management: In a paragraph describe what it is and why many organizations are moving in that direction for managing DNS and DHCP.**<br>

<br>IP Address Management (IPAM) is a suite of tools that automatically discover IP address infrastructure servers and DNS servers on your network and allow you to manage them from a central interface (3). It allows you to track and manage an IP address space in a TCP/IP network. It allows you to see which addresses have been assigned, which are available, and what is causing issues. It tracks when IPs are assigned and released and creates logs of who has what. These records include hostname, device hardware requirements, assignment status and last activity time. IPAM also allows you to organize your assigned IPs and other items into subnets and segments. Many organizations use this because it allows you to easily see and manage all your IPs in your network. It has a dashboard and trend views to visualize what your IP space looks like and what it might need (7).<br>


<br>**Work Cited**<br>
(1) Adhithiya K, V. (2025, May). Configuring DNS Recursion and Forwarder settings. Pitstop. https://pitstop.manageengine.com/portal/en/kb/articles/configuring-dns-recursion-and-forwarder-settings<br>
(2) Infoblox. (n.d.). Chapter 18 DNS views. docs.infoblox.com. https://docs.infoblox.com/space/NAG8/22280613/Chapter+18+DNS+Views<br> 
(3) Robinharwood. (n.d.). Ip Address Management (IPAM). Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/ipam-top<br>
(4) Team, V. (2024, July 22). Securing your recursive DNS server. https://vercara.digicert.com/resources/securing-your-recursive-dns-server<br>
(5) U.S. Department of Homeland Security. (2019, June 4). DNS amplification attacks | CISA. Cybersecurity and Infrastructure Security Agency. https://www.cisa.gov/news-events/alerts/2013/03/29/dns-amplification-attacks<br>
(6) US-CERT. (2006). The continuing denial of service threat posed by DNS recursion (v2.0) US-CERT. https://www.cisa.gov/sites/default/files/publications/DNS-recursion033006.pdf<br>
(7) What is Ipam?. Infoblox. (2025, September 4). https://www.infoblox.com/glossary/ipam-ip-address-management/<br>
(8) What is recursive DNS? | cloudflare. Cloudflare. (n.d.). https://www.cloudflare.com/learning/dns/what-is-recursive-dns/<br>

