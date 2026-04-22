# Difference between Region, AD and FD

## What is Region in OCI 
- Region is a geographical area where Physical Data Centers are available which means where actual data is present in multiple servers known as data centers. Different organizations takes different locations are per there requirements , known as Availability Domains (AD)
- These regions provide high-availability infrastructure (network, power, cooling) to host cloud resources while ensuring data sovereignty, low-latency   connectivity, and disaster recovery across multiple sites.

## What is Availability Domains (AD) 
- The region containing the Data Centers Infrastructure is know  as Availability Domains(AD). Each region has 1,2,3 ADs as per requirements 
- In Each region ADs are available at different locations so that any failure occurs then will get backup data from other AD. for example if AD1 is  
  down because of power failure then AD2 will recover as per requirements that will give smooth application running.
- As a Cloud Service provider our responsibility to take care of data so  cloud company usually keeps data in different ADs and cost only bandwidth and     
  maintenance charges from client
- Each AD has its own power, cooling, and network connectivity

 ###  Region and ADs  Example 
- If We choose Region, India South (Hyderabad) Then ADs are located in different location at Hyderabad. Hyderabad AD1, Hyderabad AD2, Hyderabad AD3

## What is Fault Domain (FD)
- Fault Domains define the group of virtual machines that share a common power source and network switch 
- FDs are logical groupings of hardware within an AD. They help protect workloads from hardware failures. 
- Each AD typically has 3 FDs.
- A Fault domain is a grouping of hardware and infrastructure within an availability domain. Fault domains enable you to distribute your instances so    that they are not on the same physical hardware within a single availability domain. As a result, a hardware failure or hardware maintenance that affects one fault domain does not affect instances in other fault domains.


# Comparison Between Region, ADs and FDs
Feature | Region | Availability Domain (AD) | Fault Domain (FD)
-- | -- | -- | --
What is it? | Geographic Location | Isolated Data Center | Logical Rack/Hardware group
Protects against | Entire Country/Area disaster | Entire Data Center failure | Single Rack/Hardware failure
Hierarchy | Top Level | Inside a Region | Inside an AD
Number | Dozens globally | 1 or 3 per Region | Exactly 3 per AD

