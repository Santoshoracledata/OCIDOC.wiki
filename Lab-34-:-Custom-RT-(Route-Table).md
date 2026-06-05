# Custom RT (Route Table)

**What is a Route Table?**

A Route Table is a set of routing rules that determines where network traffic should be directed. Each route rule contains:

• Destination CIDR Block (where the traffic is going)

• Target (gateway or next hop that should receive the traffic)

OCI uses these rules to forward traffic to the correct destination.


## What is a Custom Route Table?
- Here we write the rule as per our requirements.
- A Custom Route Table helps us decide where network traffic should go by creating our own routing rules for specific subnets or resources in OCI.

**Difference Between Default Route Table vs Custom Route Table**

Default Route Table | Custom Route Table
-- | --
Created automatically with the VCN | Created manually by the user
Basic routing configuration | Advanced and customized routing
Same routing can be applied to multiple subnets | Different routing for different subnets
Limited flexibility | Full control over traffic flow


***
## Benefits to create Custom Route Tables in OCI over a Default Route Table?

**A Custom Route Table in OCI is a user-defined route table that allows administrators to control network traffic by creating specific routing rules and associating them with subnets or resources based on business and security requirements.**

## Example

### Suppose we have a VCN with two subnets:

**1. Public Subnet (Web Server)**

**Route Rule:**

**Destination**: 0.0.0.0/0

**Target**: Internet Gateway

This allows the web server to communicate with the internet.

**2. Private Subnet (Database Server)**

**Route Rule:**

**Destination**: 0.0.0.0/0

**Target**: NAT Gateway

This allows outbound internet access for updates and patches while preventing direct inbound internet access.


### Common Route Targets

Target | Purpose
-- | --
Internet Gateway | Public internet access
to | Outbound internet access for private subnets
Service Gateway | Access OCI services privately (Object Storage, etc.)
DRG (Dynamic Routing Gateway) | Connectivity to on-premises networks or other VCNs
Private IP | Route traffic through a firewall or network appliance


***

## Why We Use Custom Route Tables?

• Network segmentation

• Better security control

• Different routing policies for different subnets

• Traffic steering through firewalls

• Hybrid cloud connectivity through DRG

• Separate routing for public and private workloads


***

# Steps to Create a Custom Route Table

### 1. Click On Burger Menu -> Navigate to Networking -> Virtual Cloud Networks (VCN) -> Select VCN -> Select Routing -> Click Create Route Table.

<img width="1260" height="518" alt="crt" src="https://github.com/user-attachments/assets/fc9c4175-b91b-47bd-80b7-d80cb6e85f35" />

***

<img width="1298" height="462" alt="crt1" src="https://github.com/user-attachments/assets/e8951c28-9b87-4a21-82aa-0b0410bbd464" />

***

<img width="1219" height="526" alt="crt2" src="https://github.com/user-attachments/assets/8f6d2f47-45cf-46b1-bc43-11089a6549f3" />

***

- Click on Create Route Table

- Add Below Details

  Name : hub_publicsubnet_rt

  Create In Compartment : Hub_Network_compartment

- Then Click on Create Button
<img width="1329" height="529" alt="crt3" src="https://github.com/user-attachments/assets/9ed45f7f-6b8c-4fdb-984c-685be9ca307c" />

***
### 2.  click on custom newly created route table (hub_publicsubnet_rt) and add new route rules
<img width="1330" height="539" alt="crt4" src="https://github.com/user-attachments/assets/f9bca5a4-cd71-4fdf-ab40-4269f9a59464" />

***
- Then click on newly created "hub_publicsubnet_rt" route and click on Add Route Rules button
<img width="1319" height="527" alt="crt5" src="https://github.com/user-attachments/assets/9c0216e0-9a00-4df2-9740-43403adbcfc3" />

***
**-Add Below Details to route and then Click on Add Route Rules button**

• Select target type : Internet Gateway

• Destination CIDR Block: 0.0.0.0/0

• Select Target Internet Gateway compartment : Hub_Network_compartment

• Target Type: NAT Gateway

<img width="1330" height="527" alt="crt6" src="https://github.com/user-attachments/assets/a18d65f0-7a8a-4759-92bc-8a23a5887f9b" />

***

<img width="1336" height="513" alt="crt7" src="https://github.com/user-attachments/assets/e21caa93-63ac-4b26-acd0-361405af4db1" />

***

### 3. Now attach the Custome Route Table to subnet

**-Go to the subnet, select public subnet and attach the newly created custom route table.**

<img width="1332" height="519" alt="crt8" src="https://github.com/user-attachments/assets/c1a316d3-d9d0-435a-8026-42993a3a3692" />


***

**-click on public subnet-HUB_NETWORK and go to action and select edit**

<img width="1339" height="478" alt="crt9" src="https://github.com/user-attachments/assets/bde9d858-321a-4d74-bd8f-68b5a7d3f8db" />

***

**-Then Add Custom Route "hub_publicsubnet_rt" to Route Dropdown menu**

<img width="1332" height="521" alt="crt11" src="https://github.com/user-attachments/assets/ab359309-226b-4a3b-a0d0-5671289fecf6" />

***

**-Custome Route Table Is Added**

<img width="1339" height="469" alt="crt12" src="https://github.com/user-attachments/assets/2e82a085-b81e-4752-ba63-580be0b23ef8" />



















































