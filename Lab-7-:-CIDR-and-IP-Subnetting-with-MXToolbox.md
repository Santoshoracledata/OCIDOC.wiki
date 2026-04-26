# What is CIDR?

- CIDR (Classless Inter-Domain Routing) is a way to represent IP ranges using: IP address / prefix length

Example:

- 192.168.1.0/24
- /24 means:
- First 24 bits = network
- Remaining bits = hosts

- CIDR → Subnet Mask

CIDR      Subnet Mask             Hosts
/8         255.0.0.0
/16        255.255.0.0
/24        255.255.255.0
/30        