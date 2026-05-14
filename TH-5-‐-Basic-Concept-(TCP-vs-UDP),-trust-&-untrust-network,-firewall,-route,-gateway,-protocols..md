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

| TCP (Transmission Control Protocol)  | UDP (User Datagram Protocol) |
| -------------------------------------| ---------------------------- |
| Content Cell                         | Content Cell                 |
| Content Cell                         | Content Cell                 |
|                                      |                              |
|                                      |                              |
|                                      |                              |
|                                      |                              |
|                                      |                              |
|                                      |                              |
































