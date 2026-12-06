Welcome to the Net-150 wiki!

Written by Kasey Dunshee

## Remember, for each lab, your tech journal should include:

#A brief (one-sentence) summary describing what you did in the lab.
#Any commands or instructions that you found useful and will need to use again in the future.
#Any problems you ran into during the lab and what troubleshooting steps you took to fix them.
#Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document.

***
Packets - Like mailing letters. Packets need addressing to be sent from the sender to the receiver and back.

Addressing: To send data across the internet, any computer needs both a physical and a logical address. The logical address is where the device is on the internet. The physical address is where the device is physically located and is specific to each device.

The OSI Model:

Application - The GUI for end users
Presentation - Encoding and encrypting.
Session - Establishing a session between devices.
Transport - Port numbers indicate to the receiver which application the data is for.
Network: IP addressing for the sender and receiver.
Data Link - Packets going into the media.
Physical - Electrical signals on/off

HTTP - Hypertext Transfer Protocol - 83
FTP - File Transfer Protocol - 20/21
SSH - Secure Shell - 22
DHCP Server - Dynamic Host Configuration Protocol - 67
HTTPS - Hypertext Transfer Protocol Secure - 443

MAC address - Media Access Control - the physical address that controls where things go and where things come in.


***
9/1/2026 Topologies:
Types of Networks

Area networks are distinguished from one another by their area coverage.

* LAN - Local Area Network
> A room of connected devices or a house.
* WAN - Wide Area Network
> A country or multiple LANs connected.
* MAN - Metropolitan Area Network
> An entire city or department.
* PAN - Personal Area Network
> For one person to use and connect their devices.


Ethernet: Wired internet that is physically connected

Wi-Fi: Internet that uses radio waves to transmit data. Wi-Fi stands for wireless fidelity.

Bus Topology - connected with one "bus" or route for data to be connected.
Pros 
*Simple
*Uses Less Cable

Cons
*Breaks in Cable
*Whole Network is Down!

Ring Topology - Not common in LANs. Found typically in factories to loop commands.
Pros 
*Every System Gets Their Turn
*No Collisions, And More Predictable

Cons
*Many Systems Are Often Idle 
*Can Be Inefficient on "Bursty" Nets

Mesh Topology - All devices are connected
Pros
*Highly Redundant Paths
*Fault Tolerant

Cons
*Complicated Cabling (Expensive and hard to work with)
*Does not scale well

Star Topology - All devices are connected to one device
Pros
* Cable break only affects one node
*Nodes don't share a cable to the central device

Cons
*If the switch/router goes down, then the entire system goes down.
* Still uses lots of cabling

Star Mesh Hybrid Topology - Most common Topology
Pros
*Balance of efficiency and redundancy 


Things to consider:

How do you deploy workstations and switches in Packet Tracer?
In the bottom-left corner of Packet Tracer, there are various icons. When hovering, if you select "End Devices," you can find PCs to deploy. Switches can be found in Network Devices. 

How do we connect these devices with cables?
If you select Connections in the bottom-left corner, a bar will appear with different connection options. Click the desired one, then click the first device and select the port. Then connect the wire to the destination device.

How do you access the command-line terminal on a Packet Tracer PC?
If you click a device and then switch to the Desktop tab, you can run the terminal program. 
***
9/4/2026 
The MAC address is embedded in a NIC card, or Network Interface Card. A MAC address is 6 bytes or 12 hexadecimal digits.
Hexadecimal is base 16, meaning that there are 16 digits in hex. 
This is an image of a hexadecimal chart: [Chart](https://mathmonks.com/number-system/binary-to-hexadecimal)
MAC addresses provide Layer 2 addressing. 
As users, we want to use addresses that are assigned logically, not physically, like at a factory.
3 components to a computer network address:
1. network ID
2. Host ID
3 MAC Adress
IP address
32-bit number as four 8-bit numbers
Contains network ID and host ID
Subnet masks define how many bits are in the IDs
/16 subnet mask is 255.255.0.0
/24 subnet mask is 255.255.255.0

What is a MAC address, and what are its components?
MAC addresses are physical address to identify a device, and they contain hexadecimal notation.

How to get a MAC address?
MAC addresses are listed in the packet, so you have to click on them for details. Information is listed in the GUI in the bottom left.

What is Wireshark, and how to use it? 
Wireshark is packet-capturing software that helps with network tracking. In this specific lab, we used it to capture packets from IP addresses we pinged to read data and learn how it works.

How to find a protocol in Wireshark.
Wireshark lists all protocols with the packet it's associated with in the main terminal.
***
9/8/2026
* LAN - Local Area Network
Connects NIC to NIC, on a Layer 2 broadcast

LAN-Hubs - a star topology to connect all devices.
Hubs are dumb Layer 1 devices and do not inspect packet addresses; they just send packets to everything.

LAN devices-switches

Most modern LANs use a "switched star" topology. Switches actually look at the packets and will send them to the corresponding address or port number.

Switches store MAC addresses and port information in a table.


Hubs: 
* Layer 1 device
* Only takes in and sends data to all devices
Switch:
* Layer 2 device
* MAC table -examines Ethernet frames

Address Resolution Protocol (ARP)

ARP cache is used to store MAC addresses of recently resolved IP addresses.

MAC addresses and Default Gateway 


Tech Journal Lab 3.1 ARP Observation 9/8/2026

The default gateway is 10.0.17.2 - I used Ip route show for this
My address: 10.0.17.7

A brief (one sentence) summary describing what you did in the lab.

Any commands or instructions that you found useful and will need to use again in the future.
IP route show - this shows your own IP address
sudo ip -s -s neigh flush all - to clear ARP requests.s

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
You cannot get Google's MAC address using ARP. This is because ARP is used for your LAN only. Any outside ping uses ICMP, which uses an IP address.

ARP is specifically used on LAN connections, whereas ICMP is used to connect to the wider WAN.
***
9/13/2026
Lab 3-2 - Exploring Broadcast Domains

IPCONFIG - the Windows version of obtaining the IP address
getmac -v - to get the MAC address on Windows

Make sure you understand A.RP.
ARP is used to retrieve a MAC address on the same LAN, unlike ICMP, which retrieves a device's location over a much larger network using an IPv4 address.

Make sure you know how to capture a packet and how to look through network traffic. 
Using Wireshark, if you click the blue fin in the upper left corner, it will start capturing packet data. To stop the capture, click the red square.
***
9/15/2026 

Subnetting - subdividing the network for security or organizational purposes.

Computers read IP addresses as ones and zeros. 
People read IP addresses as 4 octets.

An IP is broken into the network ID and the host ID by the subnet mask. 
Initially, IP addresses were split up into ranges called “classes”.
• Class A = 1.0.0.0 – 127.255.255.255 (SNM = /8)
o Typically for ISPs and large corporations
• Class B = 128.0.0.0 – 191.255.255.255 (SNM = /16
o Typically for universities and medium-sized businesses
• Class C = 192.0.0.0 – 223.255.255.255 (SNM = /24)
o Typically for small businesses and home networks
• Class D and E do exist but are not applicable here.
o Multicasting (i.e., streaming and stock market data) and research

Private ranges are not routable on the Internet
• A = 10.0.0.0/8
• B = 172.16.0.0/12
• C = 192.168.0.0/24
Reserved Ranges
• A = 127.0.0.0/8 Loop back
• B = 169.254.0.0/16 Link-Local Host Only

 ##Lab 4.1
 This lab was pretty easy and mainly was just using ipconfig to find my address, then converting to binary. 

***
9/22/2026 more subnetting.
Routing tables - keep track of IP addresses so the router can send packets across the internet.

Cisco IOS - many Cisco devices have GUIs, though network admins typically use CLI.

Cisco config: Cisco IOS can be configured by essentially one big text file.
Entering a command will either rewrite, delete, or add a new config.

CIOS Command Modes - this will configure the level of command or how much is being changed.

 Up arrow - displays last used commands.

 ? - options for a command

 TAB - auto-complete command

To delete configurations, you can add "no" to a command.

***

##9/29/2026
CIDR slash - how many bits in the IP address are used for the subnet mask and are used for the network ID, not the host ID.
Champlain College uses 216.93.144.0/20
Although subnets like Skiff and Joyce use 192.168.0.0/24
NAT, or Network Address Translation, is used to map private to public IPs efficiently. 
Subnet Design Example
Usable private address space 


# 10/2/2026    Lab6.1 and 6.2

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-2fd3192f-7fff-339b-1ce4-434f97ad7ac1"><div dir="ltr" style="margin-left:-34.5pt;" align="left">
Name | # Of Hosts | CIDR | Increment | Network Address | First Usable Host Address | Last Usable Host Address | Broadcast Address
-- | -- | -- | -- | -- | -- | -- | --
Sales | 1200 | /21 | x.x.8.0 | 172.16.0.0 | 172.16.0.1 | 172.16.7.254 | 172.16.7.255
Manufacturing | 612 | /22 | 4.0 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255
Engineering | 31 | /26 | .64 | 172.16.12.0 | 172.16.12.1 | 172.16.12.63 | 172.16.12.64
Accounting | 24 | /27 | .32 | 172.16.12.64 | 172.16.12.65 | 172.16.12.94 | 172.16.12.95
HR | 10 | /28 | .16 | 172.16.12.96 | 172.16.12.97 | 172.16.12.110 | 172.16.12.111
Router | 2 | /30 | .4 | 172.16.12.112 | 172.16.12.113 | 172.16.12.114 | 172.16.12.115

</div><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Lab 6.1 Table</span></p><br /></b><!--EndFragment-->
</body>
</html

This chart helped me visualize how to make network addresses using VLSM.        
Note: make sure you're reading the table correctly; I accidentally messed up all the IP addresses and had to restart.

Toggling the PDU chart helps me look at all the different PDUs being sent. 

10/20/2026

Routing tables: 

RIP - Routing Information Protocol - Routers will list the networks they are connected to.

Routing protocols 

IGP (Interior Gateway Protocol) -is used to refer to the process running on routers inside an organization's network
>OSPF
>RIP
>ISIS

EGP (Exterior Gateway Protocol) -is used to convey information between organizations.
>BGP

On Cisco Routers, configuring RIPv2 is pretty simple:
1. Enable RIP by using the router rip global config command
o R1(config)# router rip
2. Instruct the router to use RIPv2 with the version 2 command
o R1(config-router)# version 2
3. Tell RIP which connected networks to advertise by using one
or more network commands.
o R1(router-config)#network 192.168.3.0
o R1(router-config)#network 192.168.1.0

Lab 9-1 Packet Tracer - RIP Lab
To get to router config mode, use the "enable" command followed by the "config t" command.


Add an entry for configuring RIPv2 on Cisco
after enabling config terminal, to add networks, use the network x.x.x.x command for all networks connected to the router.

Include any troubleshooting steps you had to take
Mainly I just had to keep using the time skip to keep fast forwarding.


Lab 10-1 Simple Routing
How do you set the IP and subnet mask on different interfaces of a multilayer switch?
Using the different ports to set up network traffic by assigning each a different IP.
How do you enter simulation mode in Packet Tracer?
in the bottom right, just click.
How do you set which types of packets you want to see in Simulation Mode?
Click on Edit Filters and click on the type of packet you are trying to see.


10-2 

10-3
Easy lab: setting up a server to look at HTTP.
Ensure to save VRAM. 

10-4
What reasons would organizations have for using a sniffer on their network? 
A sniffer can ensure data is sent correctly and provide an in-depth view of packets as they travel the network. A sniffer could also be used to see what data is going in and out of a network.

To exclude one IP address, we run the command: ip dhcp excluded-address [ip address]
To exclude a range of IP addresses, we use the command: ip dhcp excluded-address [ip address start] [ip address end]


 ip dhcp pool [pool name] is used to define the pool being used 


Used after defining the pool: 
network [network address] [subnet mask]: will define the network being used
 default-router [ip address]

show ip dhcp pool: to see the setup pool

Kahoot 11/6/2026
Next-hop address has to be a router address.
Interface number is not a metric in routing tables
Trunk ports are used to connect VLANs
VLANs improve network performance and are helpful for organizations.
OSPF = 

11-1 & Homework quiz:
Entry for creating VLANs on a switch

Entry for configuring an interface as an Access port

Entry for configuring an interface as a Trunk port
VLAN lab:
Trunk ports are used to connect routers, and Access ports connect to the actual computer to configure the VLAN.

11/10/2026
Lab 12-1
Wireless Networking: 
LANs are either connected by twisted pairs or Ethernet, or wirelessly using 802.11 standards. 
Benefits of wireless networks
* increased mobility
* Lower cost
* Installation speed
* scalability
<html>
<body>
<!--StartFragment-->
Wi-Fi Generation | IEEE Standard | Release Year | Frequency Bands | Max Theoretical Data Rate | Channel Widths | MIMO Technology
-- | -- | -- | -- | -- | -- | --
— | 802.11 | 1997 | 2.4 GHz | 2 Mbps | 20 MHz | No
Wi-Fi 2| 802.11a | 1999 | 5 GHz | 54 Mbps | 20 MHz | No
Wi-Fi 1 | 802.11b | 1999 | 2.4 GHz | 11 Mbps | 20 MHz | No
Wi-Fi 3 | 802.11g | 2003 | 2.4 GHz | 54 Mbps | 20 MHz | No
Wi-Fi 4 | 802.11n | 2009 | 2.4 GHz, 5 GHz | 600 Mbps | 20, 40 MHz | Single User (SU-MIMO)
Wi-Fi 5 | 802.11ac | 2013 | 5 GHz | 3.5 – 6.9 Gbps | 20, 40, 80, 160 MHz | Multi User (MU-MIMO)
Wi-Fi 6 / 6E | 802.11ax | 2019 / 2021 | 2.4 GHz, 5 GHz, (6 GHz for 6E) | Up to 9.6 Gbps | 20, 40, 80, 160 MHz | Multi User (MU-MIMO)
Wi-Fi 7 | 802.11be | 2024 | 2.4 GHz, 5 GHz, 6 GHz | Up to 46 Gbps | 20, 40, 80, 160, 320 MHz | Multi User (MU-MIMO)

<!--EndFragment-->
</body>
</html>

Wireless protocols will
Authenticate
Associate
Deliver
Provide Privacy

The wireless network is connected to an Access point that connects the wireless LAN to the Wired LAN

SSID is the Service Set Identifier, or the name of the wireless network.
As more SSIDs are added, the available bandwidth becomes more crowded.                      
Wi-FI channels operate primarily at the 2.4 GHz frequency.

There are 11 channels, each 20MHz wide, and a total bandwidth of 100MHz is available.
The math does not add up, so channels overlap!

A Wi-Fi site survey helps visualize where the signal is the strongest and where it is not. 
WPA2 (Wi-Fi Protected Access) - provides authentication and encryption. 
Authentication is provided through a Pre-shared key and/or enterprise login.

11/17/26
Cyber attack
Step 1: Reconnaissance
Step 2: Probe
Step 3: Exploit

ICANN (Internet Corporation for Assigned Names and Numbers)

IANA (Internet Assigned Numbers Authority)

Network-Based Defense:
access control
* Passwords
* Type of network

NAT (Network Address Translation) - Using private addresses, a router translates the address into one public-facing address.

Firewalls - traffic that goes in and out of a network that is blocked or allowed by a rule set.
Firewalls use both layers 3 and 4 (IP addresses and ports)
There are layer 7 firewalls that can block applications.

Intrusion Prevention and Detection

IDS (Intrusion Detection Systems) monitor network traffic and wait for a human to review alerts
IPS (Intrusion Prevention Systems) inspects packets and blocks a malicious connection

Signature-based IPS - Any common malicious packets are blocked
Reputation-based IPS - maintains a list of "bad" IP addresses
Anomaly-based IPS - can monitor the flow of the network that seems abnormal, like the size of packets or weird frequent connections.

VPN (Virtual Private Network) encrypts remote access and prevents network sniffing.
Troubleshooting is methdology behind finding a problem.
Gathering information
Analyse information
Eliminating Possible causes
Formulating a hypothesis
Testing the hypothesis
Solving the problem


## Problem solving methods:
Top-down approach - The goal of the top-down approach is to find the highest OSI layer
that is still working.

Bottom-down approach - Going from layer one to the highest layer

Divide and conquer -On larger or more complex systems, it can be helpful to try and
isolate generally where the problem is – and then use another
approach
• Can the Web Server ping the router?
o Yes, the problem is likely on the client side
• Can the client ping the router?
o Yes, the problem is server-side

Follow the path - A variation of divide-and-conquer, tests each hop along the way.

Spot the difference - what effects are present now, or what isn't present now

Move the problem approach - swapping out components could narrow down the problem.






***






## FINAL Tech journal entry
# Final review notes
***
OSI Model - Layers 1-4 - Devices - OSI layer, function, configurations needed, etc. - Hub - Switch - Multilayer Switch - Router
***
•Application - The GUI for end users
* Presentation - Encoding and encrypting.
* Session - Establishing a session between devices.
* Transport - Port numbers indicate to the receiver which application the data is for.
* Network: IP addressing for the sender and receiver.
** Router
** Multi-layer switch
* Data Link - Packets going into the media.
** Switch
* *Multi-layer switch
* Physical - Electrical signals on/off
** Hub

Addresses/configuration
What does a MAC address look like
Identify vendor/manufacturer/OUI and UID of MAC address
What does an IPv4 address look like
How do you define the network ID and host ID of an IP address
Reserved/private IP address ranges
***
* MAC Address Format: 48-bit (6-byte) physical hardware address shown as 12 hex digits (0–9, A–F), usually split into six pairs separated by colons (00:1A:2B:3C:4D:5E), hyphens (00-1A-2B-3C-4D-5E), or Cisco dots (001a.2b3c.4d5e). Broadcast is FF:FF:FF:FF:FF:FF

* OUI vs. UID: The OUI (Organizationally Unique Identifier) is the first 24 bits (first 3 bytes / 6 hex chars) assigned by IEEE to identify the vendor (e.g., Cisco, Intel, Apple). The UID (Unique Identifier / NIC-specific part) is the last 24 bits (last 3 bytes / 6 hex chars) assigned by the vendor to that specific interface

* IPv4 Address Format: 32-bit logical address written in dotted-decimal notation as four 8-bit octets (0–255 each), such as 192.168.10.25

* Network ID & Host ID: The subnet mask (1s = network bits, 0s = host bits) splits an IPv4 address. Bitwise ANDing the IP and subnet mask gives the Network ID (all host bits 0). Setting all host bits to 1 gives the broadcast address; everything in between is usable Host IDs

Reserved / Private IPv4 Ranges (RFC 1918):
• 10.0.0.0 – 10.255.255.255 (/8)
• 172.16.0.0 – 172.31.255.255 (/12)
• 192.168.0.0 – 192.168.255.255 (/16)
• Other common reserved blocks: 127.0.0.0/8 (loopback), 169.254.0.0/16 (APIPA / link-local)

***
Subnet mask allocation for hosts/VLSM
Note: try to find a better VLSM table and add it to your Tech Journal
Wildcard mask
***
<html>
<body>
<!--StartFragment-->
CIDR | Subnet Mask | Total IPs | Usable Hosts (\(2^h - 2\)) | Wildcard Mask | Common Use Case
-- | -- | -- | -- | -- | --
/24 | 255.255.255.0 | 256 | 254 | 0.0.0.255 | Standard LAN / VLAN
/25 | 255.255.255.128 | 128 | 126 | 0.0.0.127 | Half /24 segment
/26 | 255.255.255.192 | 64 | 62 | 0.0.0.63 | Medium department / subnet
/27 | 255.255.255.224 | 32 | 30 | 0.0.0.31 | Small office / lab subnet
/28 | 255.255.255.240 | 16 | 14 | 0.0.0.15 | Small VLAN / management
/29 | 255.255.255.248 | 8 | 6 | 0.0.0.7 | Tiny subnet / DMZ
/30 | 255.255.255.252 | 4 | 2 | 0.0.0.3 | Point-to-point router WAN link
/32 | 255.255.255.255 | 1 | 1 (host route) | 0.0.0.0 | Single host / loopback match

<!--EndFragment-->
</body>
</html>

* Wildcard Mask: Inverse of a subnet mask (255.255.255.255 minus subnet mask). In ACLs and OSPF, 0 = bit must match, 1 = ignore / wildcard. Example: /26 (255.255.255.192) -> 0.0.0.63

***
Switches and Routers
Network topologies
MAC Address Tables
Routing tables
Default gateway
Static vs dynamic routing
Wireless routing
***

• Switches vs. Routers: Switches operate mainly at Layer 2 (forwarding frames within a LAN using MAC addresses). Routers operate at Layer 3 (forwarding packets between different networks/subnets using IP addresses).

• Network Topologies:
	• Star: All devices connect to a central switch/hub (easy to manage; central point is critical).
	• Mesh (Full/Partial): Redundant links between nodes (high resilience, more cabling/cost).
	• Bus / Ring / Hybrid: Shared line or closed loop; real networks usually combine star and mesh/tree designs.

• MAC Address Table (CAM Table): Maps learned source MAC addresses to switch ports and VLANs so traffic goes only out the right port instead of flooding everywhere.

• Routing Table: Lists known destination IP networks, prefix lengths/masks, next-hop IPs or exit interfaces, and route preference/metrics.

• Default Gateway: The local router interface IP a host uses to send traffic destined outside its own subnet.

• Static vs. Dynamic Routing:
	• Static: Manually entered routes. Predictable and low overhead, but doesn't auto-adapt to outages and gets tedious on large networks.
	• Dynamic: Routers exchange route updates automatically using protocols (RIPv2, OSPF, BGP). Adapts to link failures automatically, at the cost of CPU/bandwidth/protocol overhead.



***
VLANs
Wireless networking terms
SSID
Access Point
Channel
WPA2
DHCP
***

• VLANs (Virtual LANs): Logically split one physical switch into separate broadcast domains.
	• Access Port: Carries traffic for a single VLAN (connects to PCs, printers, APs).
	• Trunk Port: Carries traffic for multiple VLANs using 802.1Q tags (connects switches to switches or routers).
• Wireless Terms:
	• SSID: Service Set Identifier—the human-readable Wi-Fi network name.
	• Access Point (AP): Bridges wireless clients onto a wired LAN.
	• Channel: Specific radio frequency band/slice used to transmit Wi-Fi signals and reduce overlap.
	• WPA2: Wi-Fi security standard (commonly WPA2-Personal with PSK/AES or WPA2-Enterprise with 802.[1]
	• Wireless Routing: A home/SOHO wireless router combines an AP, a small switch, NAT, DHCP, and a Layer 3 router into one box.

*** 

Commands
Function and appearance of ipconfig and ipconfig /all
Function and appearance of ping
Function and appearance of tracert
Function and appearance of nslookup
***

• ipconfig: Shows basic IPv4 address, subnet mask, and default gateway per adapter.
• ipconfig /all: Shows full details—hostname, DNS servers, DHCP lease info, and Physical Address (MAC).
• ping <target>: Sends ICMP Echo Requests and measures round-trip time and packet loss.
• tracert <target>: Sends packets with incrementing TTLs to show each router hop along the path to a destination.
• nslookup <domain>: Queries DNS to resolve domain names to IP addresses (or check reverse/DNS records).

***
Protocols
ICMP
ARP
DHCP
HTTP
RIPv2
OSPF
IGP vs EGP
***

• ICMP: Diagnostic/error messaging (used by ping and tracert to report reachability and expired TTLs).
• ARP: Resolves a known IPv4 address to a MAC address on the local subnet via broadcast request/unicast reply.
• DHCP: Automatically assigns an IP address, subnet mask, default gateway, and DNS servers to clients.
• HTTP: Unencrypted application-layer web protocol (typically TCP port 80; HTTPS wraps it in TLS on TCP port 443).
• RIPv2: Distance-vector IGP using hop count 5 hops Supports VLSM/CIDR and sends updates to multicast.
• OSPF: Link-state IGP using cost (based on interface bandwidth) and Shortest Path First (SPF) to build a full topology map. Scales well with areas and supports VLSM.
• IGP vs. EGP: IGP (Interior Gateway Protocol, e.g., RIPv2, OSPF, EIGRP) routes within a single Autonomous System (AS). EGP (Exterior Gateway Protocol, e.g., BGP) routes between different Autonomous Systems (like ISPs on the internet).

***
Security
CIA foundations
Firewall
IDS vs IPS
***

• CIA Triad: Confidentiality (only authorized users read data), Integrity (data isn't altered/corrupted without detection), Availability (systems and data stay accessible when needed).

• Firewall: Enforces traffic rules (allow/deny) between networks/zones based on IPs, ports, protocols, or application state.

• IDS vs. IPS:
	• IDS (Intrusion Detection System): Monitors and alerts on suspicious activity out-of-band/passively without blocking traffic itself.
	• IPS (Intrusion Prevention System): Sits inline and actively drops or blocks malicious traffic in real time.


***
Packet Tracer 
Connect PCs to switches
Connect switches to routers
Connect routers to routers
Configure router interfaces (router port enabled, IP address, subnet mask)
Configure PCs/host devices (IP address, subnet mask, default gateway)
PDU vs ping
Configure switch ports with VLANs (trunk vs access port, assign VLAN number)
Configure wireless router and join to laptop
***

Cabling:• PC to Switch: Straight-through copper cable.
• Switch to Router: Straight-through copper cable.
• Router to Router: Serial cable (with clock rate on DCE) or Ethernet/crossover depending on port/auto-MDIX

• PC / Host Setup: Set static IP Address, Subnet Mask, and Default Gateway (or choose DHCP in IP Configuration).
• Ping: Ping sends live ICMP echo packets through simulation/real-time mode.
• PDU (in Packet Tracer Simulation mode) lets you build a custom packet/PDU and step through encapsulation and hop-by-hop movement visually
• Wireless Router + Laptop: Configure the wireless router's SSID, Channel, and WPA2-PSK security; on the laptop, swap the Ethernet module for a wireless adapter (like WPC300N in Packet Tracer) and connect using the matching SSID and passphrase.

***
Troubleshooting methodology and approaches

1. Identify the problem: Gather symptoms, check what works vs. fails, and note recent changes.
2. Establish a theory of probable cause: Start with the most common/likely cause (cable unplugged, wrong VLAN, bad gateway/DNS).
3. Test the theory: Change or check one thing at a time (ipconfig, ping gateway, check show vlan brief/interface status).
4. Establish a plan of action & implement: Apply the fix cleanly.
5. Verify full functionality & document: Confirm end-to-end access and log what broke and how you fixed it.