# What is CIDR?

- CIDR and IP subnetting are core networking concepts, and tools like MXToolbox make them much easier to work with in practice.

- CIDR (Classless Inter-Domain Routing) is a way to represent IP ranges using: IP address / prefix length 

- Classless Inter-Domain Routing (CIDR) replaces the old class-based IP system with a more flexible way to allocate IP addresses.
  Instead of classes (A, B, C), CIDR uses this format:

Example:

- 192.168.1.0 network address
- /24 means: number of bits used for the network portion
- So /24 means:
   24 bits for network
   8 bits for hosts

-- That gives:

- Total IPs: 256
- Usable hosts: 254 (excluding network & broadcast)

***
What is Subnetting?

Subnetting is dividing a large network into smaller networks (subnets).

Example:

- Network: 192.168.1.0/24
- Split into 2 subnets → /25

Each subnet:

- 192.168.1.0/25
- 192.168.1.128/25

***

## Common CIDR Blocks Cheat Sheet

<img width="744" height="423" alt="cidr image" src="https://github.com/user-attachments/assets/be4a4fe5-5908-4166-a13c-9b57355760ba" />


***

## Using MXToolbox for CIDR & Subnetting

### MXToolbox provides a simple Subnet Calculator that helps you avoid manual math.

### Steps:

Go to MXToolbox Subnet Calculator
Enter:
*  IP address (e.g., 192.168.1.0)
* CIDR (e.g., /24)
* It instantly shows:
* Network address
* First usable IP
* Last usable IP
* Broadcast address
* Number of hosts

*** 
## Example Using MXToolbox

* Input
- IP: 10.0.0.0 
- CIDR: /26


***
Output:

* Subnet mask: 255.255.255.192
* Total IPs: 64
* Usable: 62
* Range:
* 10.0.0.1 → 10.0.0.62
* Broadcast: 10.0.0.63


***

###  Why CIDR + Subnetting Matters
* Efficient IP allocation
* Reduces wasted addresses
* Improves routing performance
* Essential for cloud (AWS, Azure, etc.)


***

# MXToolbox

- MXToolbox is a web-based toolset used by network engineers and cloud architects to:
 Check DNS records Analyze IP addresses Troubleshoot email (MX records) Detect blacklisting issues Test network connectivity

- https://mxtoolbox.com/subnetcalculator.aspx
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e5310ef0-13d2-4e15-b58e-246380f65f62" />






















