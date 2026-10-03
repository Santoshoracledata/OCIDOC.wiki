# Creation of Network and Subnet

- In Oracle Cloud Infrastructure (OCI), a Network (VCN - Virtual Cloud Network) is a customizable, software-defined private network you set up in OCI regions. 

- A Subnet is a logical subdivision of that VCN's IP address range, dividing it into smaller, secure segments for organizing resources like virtual machines, databases, and load balancers

***

## Key Aspects of OCI Network and Subnet:

- VCN (Network): Acts as the foundational network, providing CIDR blocks, route tables, security lists, and gateways.
- Subnet: Subnets are assigned a specific range of IP addresses and can be Public (internet-accessible) or Private (secured from the internet).
- Regional Structure: Modern subnets are generally regional, spanning across all Availability Domains (ADs) within a region, though AD-specific subnets          
  exist.
- Components: Subnets utilize Route Tables (for directing traffic) and Security Lists or Network Security Groups (NSGs) for firewall-like security.

## Synonyms/Related Terms:
- VCN: VCN, Virtual Cloud Network, Cloud Network, VCN.
- Subnet: Subnetwork, Logical Segment

## Usage Examples:
- Public Subnet: Used for internet-facing resources like Load Balancers, Bastion hosts, or Web Servers, requiring a Route Table with an Internet Gateway.
- Private Subnet: Used for databases, application servers, or back-end services that do not need direct public internet access.
- Hybrid Connectivity: Using a VCN to connect on-premises networks to Oracle resources via VPN or FastConnect

***
# How to create VCN in OCI

- First we create a Hub_Compartment under application compartment here application compartment name is St_practice2, click on burger menu then click on identity and security then compartment.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cf62b9f8-2036-4a2d-b07b-412dca1cab34" />

***

- click on compartment then select your application compartment that is st_pratice2
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/61727733-cf65-43e0-8f02-ff2253c160ad" />

***

-  Then click on create Compartment Button and give name as Hub_compartment and then click on create 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/68b72cc5-acc7-4bdd-b963-43e082a129bc" />

***

- After that create to sub compartments under hub_compartment where  actual services are assigned the subcompartment names are Hub_network_compartment and Hub_compute_and_storage_compartment for this two compartment select parent compartment is Hub_compartment

Hub_network_compartment
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/918bf309-1e5f-4d6e-a8d8-8fa7bb1b75f9" />

Hub_compute_and_storage_compartment
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9561ed28-56da-429f-9a45-39511319e826" />

- this way 2 service compartments are created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c334d6f9-286c-4f52-a674-a38b498435ec" />

***

- Here We now create VCN , click on burger menu then networking then virtual cloud network (VCN)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/629ae7cb-ec6e-4db1-97d3-c8a8974946d8" />

***
- select Hub_network_compartment 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1b7d2744-e5d3-4fb8-afcf-15ab6a1b5f4f" />

***
- Then click on ACTION Button and select start VCN Wizard 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a4e645d-fde1-4c95-a9c3-df149238f054" />

***

-Click on Start VCN Wizard 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b88080c1-2af3-40c9-bafe-aafea86033a9" />

- 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/572412d1-7935-459c-9023-3fb41ef6dab5" />

-scolll down
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f72bc62e-eb3a-40ef-830e-f9d658eb5ba0" />

- give name as HUB_NETWORK

- configure VCN select CIDR block to 24 that is 10.0.0.0/24 (10.0.0.0/16 is a default IP present in VCN change it to as per our convenient IP Masking)

<img width="1341" height="647" alt="vcn" src="https://github.com/user-attachments/assets/3f523707-0f87-4507-95e0-c39844f9351d" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5c3d94c5-0e90-4a74-a891-cfcdf924f22b" />

- Below that we are going to create to subnets which is ranging from  IP 10.0.0.0/25  to 10.0.0.128/25 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bbab0388-713f-4b76-bea3-df7c1592c613" />

- Then Click on CREATE button 

# We are creating one bigger network for one particular company whose asking to onboard there application into oracle cloud and in this one bigger network we are creating two smaller networks which we call subneting like IANA give a network we are designing network which is this  10.0.0.0/25 to 10.0.0.128/25 range to onboard application








































