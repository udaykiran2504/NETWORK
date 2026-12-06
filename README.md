what is a network?

network is a collection of devices which are interconnected to each other through a medium (internet or cables) to communicate With each other, share data, share resources like printer with each other etc.

what are devices ?

devices are nodes in the network (A node is any physical or virtual connection point in a network that can create, receive, store, or forward data) 

there are two types if devices 
1. network devices ( switch's, routers, NIC cards, hubs, firewall)
2. End devices ( laptops, mobile phones, servers )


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

What is ARP?
ARP (Address Resolution Protocol) is used to map an IPv4 address to a MAC address within a local network. ARP  request broadcast but repay is unicast
IP Address
↓
Find MAC Address
↓
Save in ARP Cache

Communication Types

1. Unicast
One → One
Example:
PC1 → Server or teacher to one student 

2. Broadcast
One → All
example
PC1 → Everyone in LAN or teacher to all students

3.Multicast
One → Many (Selected Group)
example : Teacher → Section A Students

4. Anycast (Advanced)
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






