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
# TCP vs. UDP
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
## Trusted Network 
- A trusted network is one that is secure, reliable, and well-protected against unauthorized access, data breaches, and other cyber threats. Trusted networks are typically present within your larger corporate network, or in a trusted partner's network that has all the necessary security measures in place.

***
## Untrusted network
- An untrusted network refers to any network that is external to the secure internal networks managed by an organization. This type of network is considered "untrusted" because the organization does not have control over its security or management, making it a potential risk for data transmission or access.

***
##  In networking and cloud environments such as Oracle Corporation, Trusted and Untrusted Networks are security concepts used to classify networks based on how secure and reliable they are.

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
















































