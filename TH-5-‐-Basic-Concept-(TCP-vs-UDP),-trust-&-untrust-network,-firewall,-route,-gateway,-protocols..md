# What is TCP 

- What does TCP mean? TCP meaning Transmission Control Protocol, is a communications standard for delivering data and messages through networks. TCP is a basic standard that defines the rules of the internet and is a common protocol used to deliver data in digital network communications.

- TCP (Transmission Control Protocol) is a protocol that allows devices to communicate reliably over a network. It ensures that data reaches the destination correctly and in the right order, even if parts of the network are slow or unreliable.

- It works at the Transport Layer (Layer 4) of the OSI model and is an essential part of the TCP/IP protocol suite used for Internet communication.
- TCP establishes a logical connection between the sender and receiver before data transmission begins.
- It ensures that data is delivered accurately and in the same order in which it was sent using acknowledgements and sequence numbers.
- TCP detects errors using checksums and retransmits lost or corrupted packets to maintain data integrity.
- It controls the data transmission rate to avoid overwhelming the receiver and adapts to network congestion for efficient communication.

***
# What is UDP
- The User Datagram Protocol, or UDP, is a communication protocol used across the Internet for especially time-sensitive transmissions such as video playback or DNS lookups. It speeds up communications by not formally establishing a connection before data is transferred.

***
# 1.TCP vs. UDP
- TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two core protocols of the Transport Layer of the OSI and TCP/IP models. Both are responsible for end-to-end communication between applications, but they differ significantly in terms of reliability, speed, and use cases. Understanding the difference between TCP and UDP is essential for designing efficient and reliable networked systems.

- ## Transmission Control Protocol (TCP)
**TCP is a reliable, connection-oriented transport protocol that ensures accurate and ordered data delivery. It uses control mechanisms to guarantee data correctness, which makes it slower but dependable.**

- Connection-oriented protocol
- Reliable and ordered data delivery
- Higher overhead but high accuracy

## User Datagram Protocol (UDP)
**UDP is a fast, connectionless transport protocol that sends data without reliability guarantees. It is efficient for applications where speed is more important than accuracy.**

- Connectionless and lightweight
- No guarantee of delivery or order
- Low overhead and high speed

***
Differences between TCP and UDP

| TCP (Transmission Control Protocol)               | UDP (User Datagram Protocol)                  |
| --------------------------------------------------| ----------------------------------------------|
| Connection-oriented; uses a three-way handshake   | Connectionless; no handshake                  |
| Guarantees reliable data delivery                 |  Does not guarantee delivery                  |
| Uses acknowledgements (ACKs)                      | No acknowledgements                           |
|  Supports retransmission of lost packets          |  No retransmission support                    |
|Ensures packets are delivered in order             | Does not ensure ordering                      |
|Provides flow control and congestion control       | No flow or congestion control|
|Slower due to higher overhead |Faster with minimal overhead|
|Variable header size (20–60 bytes)|Fixed header size (8 bytes)|
|Treats data as a continuous byte stream|Treats data as independent messages|
|Does not support broadcasting or multicasting|Supports broadcasting and multicasting|
|Used by HTTP, HTTPS, FTP, SMTP|Used by DNS, DHCP, VoIP, Streaming|

***
#2 Trust & Untrust Network

## Trusted Network 
- A trusted network is one that is secure, reliable, and well-protected against unauthorized access, data breaches, and other cyber threats. Trusted networks are typically present within your larger corporate network, or in a trusted partner's network that has all the necessary security measures in place.

***
## Untrusted network
- An untrusted network refers to any network that is external to the secure internal networks managed by an organization. This type of network is considered "untrusted" because the organization does not have control over its security or management, making it a potential risk for data transmission or access.

***
- In networking and cloud environments such as Oracle Corporation, Trusted and Untrusted Networks are security concepts used to classify networks based on how secure and reliable they are.

### Trusted Network
 A trusted network is a network that an organization controls and considers secure.

* Managed by the organization
* Protected with firewalls and security policies
* Only authorized users/devices can access it
* Internal communication is allowed with fewer restrictions

**Examples**
* Office LAN
* Corporate data center network
* Private subnet in OCI
* Internal VCN (Virtual Cloud Network)

OCI Example
 Suppose a company creates: 

* A private subnet for database servers
* Access allowed only from application servers

This private subnet is treated as a trusted network because:

* Internet access is blocked
* Only internal systems communicate with it
* Security lists and NSGs protect it

### Untrusted Network
- An untrusted network is a network that is not controlled or fully secured by the organization.
* Open to public access
* Higher risk of attacks
* Traffic must be inspected and filtered
* Requires strict authentication and encryption

**Examples**
* Internet
* Public Wi-Fi
* External partner networks
* Public subnet exposed to the internet

**OCI Example**
- A public subnet containing a web server with a public IP is considered part of an untrusted network because:

* Anyone on the internet can try to access it
* Firewalls and security rules are required
* Traffic should pass through gateways and security controls

<img width="835" height="393" alt="Trust Untrust" src="https://github.com/user-attachments/assets/617665e4-803c-4859-a8a1-d02f0fba0f4f" />

***
<img width="505" height="341" alt="OCI Architecture" src="https://github.com/user-attachments/assets/936d4e0a-49ff-4499-ac26-2da1295292a1" />

In this architecture:

* The Internet is untrusted
* The public subnet is semi-trusted because it faces the internet
* The private subnet containing databases is trusted

***
## Security Controls Used Between Trusted and Untrusted Networks , Organizations use :
* Firewalls
* VPNs
* Security Lists
* Network Security Groups (NSGs)
* IDS/IPS systems
* Load Balancers
* Bastion Hosts

***
## Simple Analogy

**Trusted Network → Your home inside locked doors**

**Untrusted Network → Public street outside your house**

**You trust people inside your house more than strangers outside, so you apply stronger protection at the boundary.**

***

# 2.Firewall

- A firewall is a security system that monitors and controls incoming and outgoing network traffic based on predefined security rules. It acts like a barrier between a trusted network and an untrusted network (such as the internet).

## Main Purpose of a Firewall

•	Protect systems and networks from unauthorized access 
•	Block malicious traffic 
•	Allow only permitted communication 
•	Improve network security 

## How a Firewall Works

A firewall checks:
•	Source IP address 
•	Destination IP address 
•	Port numbers 
•	Protocols (TCP, UDP, ICMP) 
•	Traffic rules (Allow/Deny) 

If traffic matches an allowed rule → it passes.

If traffic violates a rule → it is blocked.

### Types of Firewalls
1. Packet Filtering Firewall : Filters packets based on IP, port, and protocol. 
2. Stateful Firewall : Tracks active connections and allows related traffic. 
3. Proxy Firewall : Acts as an intermediary between user and internet. 
4. Next-Generation Firewall (NGFW) : Advanced firewall with intrusion prevention, application control, and deep inspection. 

Example
• Allow web traffic: Port 80 → HTTP  & 	Port 443 → HTTPS 
• Block unauthorized SSH access: Port 22 blocked from public internet 

## Firewall in Cloud (OCI Example)

In Oracle Corporation Oracle Cloud Infrastructure:
• Security Lists 
• Network Security Groups (NSGs) 
• Web Application Firewall (WAF) 

are used as firewall mechanisms to control traffic.Simple Real-Life Analogy

A firewall is like a security guard at a building entrance:

• Authorized people → allowed inside 
• Unauthorized people → stopped at the gate 

# 3.Route 
- A router is a networking device that connects multiple networks and forwards data packets between them using IP addresses.It helps devices communicate with other networks, including the internet.

**Main Purpose of a Router**
• Connect different networks 
• Route data to the correct destination 
• Manage internet traffic 
• Provide communication between devices and networks 

**How a Router Works**

1. A device sends data to the router. 
2. The router checks the destination IP address. 
3. It chooses the best path for the data. 
4. The data is forwarded to the target network. 

**Functions of a Router**

• Packet forwarding 
• Path selection (routing) 
• Network traffic management 
• NAT (Network Address Translation) 

## Types of Routers
1. Wireless Router : Provides Wi-Fi and internet access. 
2. Core Router : Used inside large enterprise or ISP networks. 
3. Edge Router : Connects internal networks to external networks. 
4. Virtual Router : Software-based router in cloud environments. 

**Router in OCI**

## In Oracle Cloud Infrastructure:
• Dynamic Routing Gateway (DRG) acts like a router between OCI and on-premises networks. 
• Route tables control how traffic moves between subnets and gateways. 

**Simple Real-Life Analogy**

A router is like a traffic police officer or GPS system:
• It decides the best route for vehicles (data) to reach their destination. 

***
# 4.Gateway 
- A gateway is a network device or service that connects two different networks and allows them to communicate with each other. It acts as an entry and exit point for network traffic.

## Main Purpose of a Gateway
• Connect different networks 
• Route traffic between networks 
• Enable communication between private networks and the internet 
• Perform protocol translation when needed 

## How a Gateway Works
 When a device wants to communicate outside its local network:
1. The data is sent to the gateway. 
2. The gateway checks the destination. 
3. It forwards the traffic to the correct network or the internet. 

Example
• Your home router is usually the default gateway. 
• If your PC wants to access a website, traffic goes through the gateway to the internet. 

## Types of Gateways
1. Internet Gateway : 	Connects a private network to the internet. 

2. NAT Gateway : Allows private servers to access the internet without exposing them publicly. 

3. VPN Gateway : Connects networks securely using VPN tunnels. 

4. Service Gateway (OCI) : Provides private access to cloud services without using the public internet. 

## Gateway in OCI
**In Oracle Cloud Infrastructure, common gateways include:**

• Internet Gateway (IGW) → Public internet access 

• NAT Gateway → Outbound internet for private subnets 

• Dynamic Routing Gateway (DRG) → Connects on-premises network to OCI 

• Service Gateway → Private access to OCI services 

**Simple Real-Life Analogy** 

A gateway is like a main door or exit gate of a building:

• People inside use it to go outside. 

• Visitors use it to enter the building. 

***

# 5.Protocol
- A protocol is a set of rules and standards that define how devices communicate over a network.
Protocols ensure that data is sent, received, and understood correctly between computers, servers, and network devices.

**Main Purpose of Protocols**

• Enable communication between devices 
• Define data format and transmission rules 
• Ensure reliable and secure data transfer 

**How Protocols Work**

Protocols specify:
• How data is formatted 
• How data is transmitted 
• Error checking methods 
• Authentication and security rules 

<img width="925" height="365" alt="common protocols" src="https://github.com/user-attachments/assets/1c505023-cb0d-40b0-9550-07abcef766e4" />

## Types of Protocols

1. Communication Protocols : HTTP, HTTPS, FTP, SMTP
 
2. Routing Protocols : OSPF, BGP, RIP 

3. Security Protocols : SSL/TLS, IPSec 

## Protocols in OCI

**In Oracle Cloud Infrastructure, protocols are used in:**

• Security rules 
• Load balancers 
• VPN connections 
• Network communication 

## Simple Real-Life Analogy

**A protocol is like a language with grammar rules:**
• Both people must follow the same language rules to communicate properly.

















