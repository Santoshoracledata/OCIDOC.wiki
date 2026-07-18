# What is Topology?

- Topology refers to the physical or logical arrangement of devices and the connections between them in a network. It defines how computers, servers, routers, switches, and other devices are connected and how data flows between them.

In simple terms:

            Topology is the layout or design of a network.


# Real-Life Example

**Imagine the road network in a city.**

Houses = Computers/Servers

Roads = Network cables or connections

Traffic = Data

Traffic signals = Routers/Switches

The way the roads connect the houses determines how people travel. Similarly, a network topology determines how data travels between devices.

***

# Types of Topology

### There are two main types:

* Physical Topology
* Logical Topology

### 1. Physical Topology

Physical topology describes how devices are physically connected using cables, switches, routers, etc.

Example:


            PC1 -------- Switch -------- Server
                            |
                          Router
                            |
                         Internet


This shows the actual physical connections.


***

### 2. Logical Topology

Logical topology describes how data flows through the network, regardless of the physical layout.

For example:

Two computers may both connect to the same switch (physical layout).
The switch decides how data is forwarded (logical flow).


***
# Common Network Topologies

## 1. Star Topology (Most Common)

   
                      PC1
                       |
            PC2 ---- Switch ---- PC3
                       |
                      PC4

**How it Works**

* All devices connect to a central switch.
* Devices do not communicate directly; they communicate through the switch.

**Advantages**

* Easy to manage.
* Easy to add new devices.
* If one cable fails, only that device is affected.
* High performance.

**Disadvantages**

* If the central switch fails, the entire network stops.
* Real-World Example

Most office and enterprise LANs use a star topology.

***

## 2. Bus Topology

          PC1 ---- PC2 ---- PC3 ---- PC4


**How it Works**

All devices share a single communication cable.

**Advantages**

* Low cost.
* Simple for small networks.

**Disadvantages**

* A break in the main cable can bring down the entire network.
* Performance decreases as more devices are added.

This topology is rarely used today.


***

## 3. Ring Topology

                PC1 ---- PC2
                |         |
               PC4 ---- PC3

**How it Works**

Each device connects to two neighboring devices, forming a closed loop.

**Advantages**

**Predictable data transmission.**
**Equal access for all devices.**

**Disadvantages**

A single failure can disrupt the ring unless redundancy is built in.

***

## 4. Mesh Topology

          PC1
         / | \
       /   |  \
       PC2---PC3
       \   | /
         \ |/
          PC4

**How it Works**

Each device connects to many or all other devices.

**Advantages**

* Very reliable.
* Multiple paths exist between devices.
* High fault tolerance.

**Disadvantages**
* Expensive.
* Complex to manage.
* Real-World Example

Often used between routers in large enterprise or service provider networks.

***

## 5. Tree Topology

            Core Switch
             /      \
     Access SW1   Access SW2
      /    \         /    \
    PC1   PC2      PC3   PC4

## Advantages

* Highly scalable.
* Easy to expand.

## Disadvantages

* Failure of the core switch affects many connected devices.
* Real-World Example

Corporate campuses and data centers.

***

## 6. Hybrid Topology

A combination of two or more topologies.

Example:

          Core Switch
         /           \
     Star LAN      Star LAN
         \           /
          Mesh Connection


Large organizations commonly use hybrid designs.


***

# Hub-and-Spoke Topology in Oracle Cloud Infrastructure (OCI)

## What is Hub-and-Spoke Topology?

- Hub-and-Spoke is a network architecture in which one central VCN (Hub) connects to multiple VCNs (Spokes). The Hub contains shared networking services, while the Spoke VCNs host application workloads.

- Hub-and-Spoke is a centralized network design where one Hub VCN provides shared services such as firewalls, gateways, and routing, while multiple Spoke VCNs connect to the Hub for secure communication.

- Instead of every VCN connecting directly to every other VCN, each Spoke connects only to the Hub.


### Real-Life Example

**Think of a wheel:**


                               Spoke
                                |
                    Spoke ---- Hub ---- Spoke
                                |
                              Spoke

Hub = Center of the wheel

Spokes = Lines connecting to the center

Every spoke connects to the hub, not to each other.

### Another Example – Airport

Imagine:

Mumbai Airport = Hub

Pune Airport = Spoke

Nagpur Airport = Spoke

Nashik Airport = Spoke


If a passenger wants to travel from Pune to Nagpur:


                      Pune
                        |
                   Mumbai (Hub)
                        |
                      Nagpur


Instead of:

          Pune → Nagpur (Direct)


**The Hub becomes the central connection point.**


# Hub-and-Spoke topology is a network architecture where a central Hub VCN connects to multiple Spoke VCNs. The Hub contains shared networking resources such as Internet Gateway, NAT Gateway, DRG, Firewall, Bastion Host, and Service Gateway, while the Spoke VCNs host application workloads like Development, Testing, and Production environments.

                 Internet
                    |
              Internet Gateway
                    |
              +-------------+
              |   Hub VCN   |
              | Firewall    |
              | NAT Gateway |
              | DRG         |
              +-------------+
               /     |      \
              /      |       \
         Dev VCN  Test VCN  Prod VCN

### How It Works
* Every Spoke VCN connects only to the Hub VCN.
* Traffic between Spokes flows through the Hub.
* The Hub manages routing, security, and connectivity.

### Advantages

*  Centralized security
* Shared networking resources
* Easier management
* Better scalability
*  Lower infrastructure cost
*  Better isolation between environments

***

# Mesh Topology (Asymmetric Routing)

## What is Mesh Topology?

Mesh topology is a network architecture where every VCN is directly connected to every other VCN. Unlike Hub-and-Spoke, there is no central Hub VCN. This allows direct communication between VCNs.

Diagram
          Dev VCN
         /       \
        /         \
   Test VCN ----- Prod VCN

In this design:

Dev ↔ Test
Dev ↔ Prod
Test ↔ Prod

All VCNs have direct connectivity.

## What is Asymmetric Routing?

Asymmetric routing occurs when:

Request traffic travels through one path.
Response traffic returns through a different path.

Example :
   
             Request:
             Client → Firewall A → Server

             Response:
             Server → Firewall B → Client

Since enterprise firewalls are stateful, they expect the response to return through the same firewall. If it returns through a different path, the firewall may drop the traffic, causing connection failures.

Advantages of Mesh Topology

* Direct communication between VCNs
* Lower latency
* No central hub required

Disadvantages
*  Difficult to manage as the number of VCNs increases
*  More peering connections, route tables, and security rules
*  Higher risk of asymmetric routing if routing is not designed carefully

***

# Difference Between Hub-and-Spoke and Mesh Topology (Asymmetric Routing)


Feature | Hub-and-Spoke Topology | Mesh Topology
-- | -- | --
Architecture | One central Hub VCN connects all Spoke VCNs. | Every VCN is directly connected to every other VCN.
Traffic Flow | Traffic passes through the Hub. | Traffic flows directly between VCNs.
Routing | Centralized and easier to manage. | Distributed across multiple VCNs.
Security | Centralized (Firewall, NAT Gateway, DRG in Hub). | Security is managed separately for each VCN.
Scalability | Highly scalable; adding a new VCN only requires connecting it to the Hub. | Less scalable; connections increase rapidly as more VCNs are added.
Management | Easier to configure and troubleshoot. | More complex due to many peerings and route tables.
Cost | Lower because networking resources are shared. | Higher operational complexity and more configurations.
Latency | Slightly higher because traffic passes through the Hub. | Lower because traffic is direct.
Best Use Case | Large enterprise environments. | Small environments with few VCNs.
Asymmetric Routing | Lower risk because routing is centralized and easier to keep symmetric. | Higher risk if routes are not carefully designed, as multiple paths may exist.


***

# Architecture Diagram
 
  Hub-and-Spoke

                 Hub VCN
              (Firewall, DRG,
               NAT Gateway)
             /      |      \
           Dev    Test    Prod


Traffic from Dev → Prod:

              Dev → Hub → Prod


***

Mesh Topology

        Dev
       /   \
    Test---Prod

Traffic from Dev → Prod:

Dev → Prod

Direct communication without a Hub.

















        






