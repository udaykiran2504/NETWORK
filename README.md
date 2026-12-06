what is a network?



network is a collection of devices which are interconnected to each other through a medium (internet or cables) to communicate With each other, share data, share resources like printer with each other etc.



what are devices ?



devices are nodes in the network (A node is any physical or virtual connection point in a network that can create, receive, store, or forward data) 



there are two types if devices 

1\. network devices ( switch's, routers, NIC cards, hubs, firewall)

2\. End devices ( laptops, mobile phones, servers )





HUB: a hub is a centralized layer 1 device which is used to connect multiple devices in LAN, it is not a intelligent device ,When it receives data on one port it broadcast the data to all the ports in the network, the intendent one accepts it while others discard it , it uses half duplex method for communication, types of hubs are active and passive does not store mac address of nodes 



what is a switch ?

a switch is a layer 2 network device which connects devices with in the network (LAN) and sends/transport the FREAMEs using/based on MAC address, it is a intelligent device uses unicast, multicast, broadcast , types are manageable , unmanageable , uses both half and full duplex, stores ip and mac address of nodes



what is a router ?

a router is a layer 3 network device that connects different networks and also responsible for finding the best route to send/transport the data packets from host to destination using IP address, intelligent device select best path for communication , types wireless and core routers , used full duplex , stores ip and mac address nodes 



Switch = Wired Network

Access Point = Wireless Network

Router = Connects Different Networks





PACKET: it is used in layer3( network layer) uses IP Address for transport, Routes data between different networks. it contains DATA+ IP address

EXAMPLE

Source IP: 192.168.1.10

Destination IP: 8.8.8.8 

Data





FRAME: it is used in layer 2( data link layer), uses mac address for transport , Delivers data within the local network, it contains PACKET+MAC header+ FCS( frame check sequence) 

EXAMPLE:

Source MAC: AA:BB:CC:DD:EE:FF

Destination MAC: Router MAC 

Packet

FCS



FCS( FREAME CHECK SEQUENCE ) : FCS helps the receiving device determine whether the frame was corrupted during transmission.



What is the difference between CRC and FCS?



CRC(Cyclic Redundancy Check) = The mathematical algorithm used to detect errors.

FCS = The field in the frame that stores the CRC result.



How it works

The sender calculates a value called CRC (Cyclic Redundancy Check) based on the frame contents.

This CRC value is placed in the FCS field (4 bytes in Ethernet).

The receiver performs the same CRC calculation.

If the calculated value matches the received FCS:

✅ Frame is accepted.

If the values do not match:

❌ Frame is discarded because an error occurred during transmission.





PING: Ping command is used to check whether the system is up or not . ping uses ICMP echo replay message to verify network connectivity and measure response time between two devices  



A server may block ICMP, so a failed ping does not always mean the server is down



IP Address: an IP address is a logical address that acts as an unique identifier that has been assigned to a device on a network that uniquely identifies it and enables communication with other network 



Sub net mask: it divides the ip address in to host portion and network portion 



example:

IP: 192.168.1.10

Subnet: 255.255.255.0

Network Portion: 192.168.1

Host Portion: 10



IP Address Classes

First Octet	Class     spatiality 

1-126	         A        A provides a very large number of hosts.

128-191	         B

192-223        	 C       Most home and small office networks uses this.

224-239	         D       Multicast, Not assigned to hosts.





240-255	         E       Experimental / Research, Not assigned to normal devices.



access point : an access point is a network device that allows wireless devices to connect to wired network 



gateway: gateway is a entry and exit point that a device uses to reach another network. it is very similar router most of the time gate way uses router's IP address 



in simple words A default gateway is the router interface that a device sends traffic to when the destination is outside its local network.



the main difference between a gate way and a router is , a router is a physical network device that uses ip address to transfer the packers using IP address and routing tables , and a gate way is a device or a IP address that a host uses as the next hop to reach network outside its local subnet.



NAT( network address translator ) : it is a technique that is used by router/firewalls to translate one ip to another ip  



most common use of NAT is to convert private IP to Public IP when accessing the internet



private IP cannot be routed on the internet so the router uses NAT to translate private to public to access the internet



NAT also conserves IP address means it provides single pubic ip address for entire organization 



ex: a company has 100 systems instead of 100 public ips with the help of NAT 



NAT device(router/firewall) keep track of connection using port numbers it is called PAT( port Address translation)



types of NAT:

static NAT: one private always mapped to one public IP 

dynamic NAT: one private IP is mapped from a pool of public IPs

PAT( NAT overload): many devices share one public IP but using different port numbers 



example : 

192.168.1.10:5000 → 49.205.100.50:10001 192.168.1.20:5000 → 49.205.100.50:10002 192.168.1.30:5000 → 49.205.100.50:10003



inshort : "NAT conserves( saves/less usage ) public IPv4 addresses by allowing multiple devices with private IP addresses to share one or a few public IP addresses while accessing external networks. This reduces the number of public IPv4 addresses required."



RANGE OF PRIVATE IP 

192.168.x.x

10.x.x.x

172.16.x.x - 172.31.x.x



DNS: domain name system translates human readable domine name like google.com to IP address 142.250.xx.xx so computer can locate and communicate with each other on the network 



DNS (Domain Name System) is the naming system that translates domain names into IP addresses. A DNS server is the server that processes DNS queries and provides the corresponding IP addresses. DNS is the service, while a DNS server is the device/software that delivers that service.



Quick Memory Trick

DNS = Service/System

DNS Server = Device/Server providing that service



DNCP : dynamic host configuration protocol which automatically assigns the IP address, DNS server, subnet mask, default gateway to devices on the network 



DHCP = Protocol/Service

DHCP Server = Server that assigns IP addresses



DORA Process (Very Important)

DHCP follows DORA:

D - Discover

Client broadcasts:

DHCP Discover


Looking for DHCP server.

O - Offer

DHCP server responds:

I can give you 192.168.1.20

R - Request

Client says:

I want 192.168.1.20

A - Acknowledge

DHCP server confirms:

192.168.1.20 assigned successfully



What is ARP?

ARP (Address Resolution Protocol) is used to map an IPv4 address to a MAC address within a local network. ARP  request broadcast but repay is unicast

IP Address

↓

Find MAC Address

↓

Save in ARP Cache



Communication Types



1\. Unicast

One → One

Example:

PC1 → Server or teacher to one student 



2\. Broadcast

One → All

example

PC1 → Everyone in LAN or teacher to all students



3.Multicast

One → Many (Selected Group)

example : Teacher → Section A Students



4\. Anycast (Advanced)

One → Nearest One



subnetting and CIDR(classles intra domine routing) notations (/24,25,26,27)

/24 means that first 24 bits are network portion (same for all 25,26,27) 

and remaining are the host bits 

example : /24 means 32-24=8 this as 8 host bits as follows for all 



no of hosts per notation ( 2^(Host Bits) - 2)

example: 2^8 - 2 = 254



CIDR	Subnet Mask	  host bits     Hosts

/24	255.255.255.0	   8            254

/25	255.255.255.128	   7            126

/26	255.255.255.192	   6            62

/27	255.255.255.224	   5            30

/28	255.255.255.240	   4            14



Why do we subtract 2?



This is the important one.



For every subnet, two addresses are reserved

First Address = Network Address

Last Address = Broadcast Address



example : 

192.168.1.0/24



type	                 IP Address



Network Address	        192.168.1.0

First Usable Host	192.168.1.1

Last Usable Host	192.168.1.254

Broadcast Address	192.168.1.255





OSI model 

Think of data traveling from Layer 7 → Layer 1 when sending and Layer 1 → Layer 7 when receiving.



Sending: L7 → L1 (Encapsulation)

Receiving: L1 → L7 (De-encapsulation)



**Layer 7 - Application Layer**



Provides network services directly to end-user applications.

This is the layer users interact with.



Examples:



Chrome

Edge

Outlook

Microsoft Teams



Protocols



HTTP

HTTPS

DNS

FTP

SMTP

POP3

IMAP

Telnet

SSH



Common Problems



Website not opening

DNS not resolving

Email not sending

Teams not connecting

FTP connection failure



NOC Example



User reports:



Plain Text



www.google.com is not opening



Possible Layer 7 issue:



DNS server failure

Web server down

Application service stopped



**Layer 6 - Presentation Layer**



Purpose



Responsible for:



Data Translation

Encryption

Compression



Converts data into a format applications can understand.



Protocols/Technologies



SSL

TLS

JPEG

PNG

MPEG



Examples



HTTPS:



Plain Text



Browser



↓



TLS Encryption



↓



Internet



Problems



SSL Certificate Expired

TLS Handshake Failure

Encryption Errors



NOC Example



User gets:



Plain Text



Certificate Not Trusted



Likely Layer 6 issue.





**Layer 5 - Session Layer**



Purpose



Establishes, maintains, and terminates communication sessions.



Examples



Remote Desktop (RDP)

NetBIOS sessions

SQL sessions



Functions



Session establishment

Session maintenance

Session termination



Problems



Frequent session disconnects

Login session timeouts

RDP session drops



NOC Example



User can ping a server but RDP disconnects repeatedly.



Possible Layer 5 issue.



**Layer 4 - Transport Layer**



Purpose



Provides end-to-end communication.



Responsible for:



Reliability

Segmentation

Error checking

Port numbers



Protocols:



TCP (Reliable)



Used by:



HTTPS

SSH

FTP

UDP (Fast)



Used by:



DNS

DHCP

VoIP



Important Ports:



Protocol	Port

SSH	         22

Telnet	         23

SMTP	         25

DNS	         53

DHCP	        67/68

HTTP	         80

HTTPS	        443



Problems



Port blocked

Connection timeout

Firewall block

TCP handshake failure



NOC Example



Server is up but:



Plain Text



HTTPS Port 443 Down



Layer 4 troubleshooting.





**Layer 3 - Network Layer**



Purpose



Responsible for:



IP Addressing

Routing

Packet forwarding



Devices



✅ Router



✅ Layer 3 Switch



Protocols



IPv4

IPv6

ICMP

OSPF

BGP

RIP



Functions



Routing

Path Selection

Logical Addressing



Problems



Wrong IP Address

Wrong Gateway

Routing Failure

Network unreachable



NOC Example



Plain Text



Ping Gateway Failed



Possible Layer 3 issue.


Layer 2 - Data Link Layer



Purpose

Responsible for:

MAC Addresses

Frame Forwarding

Switching

Devices

✅ Switch

✅ Bridge


Protocols

Ethernet

ARP

STP

VLAN

Functions

MAC Learning

Frame Delivery

VLAN Segregation


Problems

VLAN Mismatch

ARP Failure

MAC Flapping

STP Loops

NOC Example

PC receives IP but cannot communicate inside the LAN.

Possible Layer 2 issue.


Layer 1 - Physical Layer

Purpose

Responsible for actual transmission of bits.


Devices


✅ Hub


✅ Repeater


✅ Cables


✅ Fiber


✅ NIC Physical Interface


Components

Cat5e

Cat6

Fiber Optic

RJ45


Problems

Cable Cut

Port Down

Fiber Break

NIC Failure

NOC Example

Interface Gi0/1 Down

Layer 1 problem.


PDU (Protocol Data Unit) at Each Layer



A favorite interview question.

PDU (Protocol Data Unit)

Layer	        PDU
Application	Data
Presentation	Data
Session	        Data
Transport	Segment (TCP) / Datagram (UDP)
Network	         Packet
Data Link	Frame
Physical	Bits


Device Layer Mapping

Device	    Layer
Hub	      L1
Repeater      L1
Switch	      L2
Bridge	      L2
Access Point  L2
Router	       L3
Layer 3 Switch L3
Firewall	L3/L4 (L7 for NGFWs)
Load Balancer	L4/L7


Quick Interview Memory Trick


Layer	Remember As
L7	Applications (HTTP, DNS, Email)
L6	Encryption & Formatting (TLS/SSL)
L5	Sessions (RDP, SQL)
L4	TCP/UDP & Ports
L3	IP Addressing & Routing
L2	MAC Addressing & Switching
L1	Cables, Signals & Bits

NOC Troubleshooting Example

"I cannot access Google."
L1
↓
Cable connected?
Wi-Fi connected?
↓
L2
↓
ARP Working?
VLAN Correct?
↓
L3
↓
IP Address?
Gateway reachable?
Ping 8.8.8.8?
↓
L4
↓
Port 443 reachable?
TCP Connection?
↓
L7
↓
DNS resolving?
Website up?
















