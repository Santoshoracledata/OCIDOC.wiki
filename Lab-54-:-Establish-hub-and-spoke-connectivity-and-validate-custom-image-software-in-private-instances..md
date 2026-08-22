# Establish hub and spoke connectivity and validate custom image software in private instances.


# OCI Hub-Spoke Connectivity – Bastion to Private Myntra Instance

The objective of this scenario is to establish and validate secure connectivity between a public Hub network and a private Spoke network hosting the Myntra application.

The Hub network contains a public Bastion Server that can be accessed from the Internet using its public IP address. The Spoke network contains the Myntra private network, where the Myntra application instance is running without a public IP address.

The Bastion Server acts as a jump server. Administrators first connect to the Bastion Server through its public IP and then establish an SSH connection from the Bastion Server to the private Myntra instance through the DRG-based Hub-Spoke connection.

The private Myntra instance is therefore never directly exposed to the Internet.

***

# Target Architecture

***

<img width="1536" height="1024" alt="655c2667-9ac1-4f3a-9fe6-ee3df9a85935" src="https://github.com/user-attachments/assets/73339675-51cf-452a-8da1-aa54466a6515" />

***

# Dynamic Routing Gateway (DRG)
Dynamic Routing Gateway (DRG) is an OCI virtual network router that acts as a central connectivity point between your VCNs and other networks.

In your Hub-and-Spoke architecture, the DRG is the component that connects the Hub VCN and Spoke VCN.

## Scenario 

                    INTERNET
                        |
                        |
              Public IP: 130.61.19.183
                        |
                        v
              +-------------------+
              |     HUB VCN       |
              |   10.0.0.0/24     |
              |                   |
              | Bastion Server    |
              +---------+---------+
                        |
                  DRG Attachment
                        |
                        v
                +---------------+
                |      DRG      |
                | OCI Router    |
                +-------+-------+
                        |
                  DRG Attachment
                        |
                        v
              +-------------------+
              |    SPOKE VCN      |
              |   10.0.1.0/24     |
              |                   |
              | Myntra Instance   |
              | Private IP        |
              | 10.0.1.39         |
              +-------------------+


***

## What the DRG actually does

Think of the DRG as a router between networks.

Your Bastion server sends traffic to:

       10.0.1.0/26  [Myntra_app_subnet]

The Bastion is in:

     10.0.0.0/24 

***


# DRG Attachment

A DRG Attachment is the connection between a DRG and another network resource, such as a VCN.

Think of it this way:

        DRG = Router
        DRG Attachment = Cable connecting the router to a network


***

# In your Hub–Spoke scenario

        HUB VCN                         SPOKE VCN
      10.0.0.0/24                     10.0.1.0/24
           |                                |
           |                                |
    DRG Attachment                    DRG Attachment
           |                                |
           +-------------+------------------+
                         |
                        DRG

***

# Working flow:

* You create a DRG as a standalone object — it doesn't belong to any single VCN.

* You attach VCN(s) to it — this creates a "DRG attachment," which is what actually lets traffic move between the VCN and the DRG.

* You attach the outside connection — either an IPSec VPN or FastConnect (dedicated private connectivity) for on-premises, or another VCN for hub-and-spoke routing.

* You update route tables in each attached VCN's subnet, pointing relevant traffic (e.g., your on-prem CIDR range) toward the DRG.

* Once attached and routed, the DRG handles moving packets between all connected networks — on-prem ↔ VCN, or VCN ↔ VCN — without you manually managing every path.

***

# Validate Architecture through Network Visualizer

# DRG Gateway 
<img width="1337" height="609" alt="drg gateway" src="https://github.com/user-attachments/assets/4a3a5ed7-1b59-47ab-881f-631770197870" />

***

# Hub DRG Attachment
<img width="1335" height="601" alt="hub_drg_attachemt" src="https://github.com/user-attachments/assets/8b7e6f8d-5f39-405d-b2fd-9f6d710747d5" />

***

# Myntra DRG Attachment
<img width="1363" height="573" alt="myntra_drg_attachment" src="https://github.com/user-attachments/assets/0f895965-28ae-4d9d-94ba-9a7fb1adb701" />

***

# Myntra Network
<img width="1335" height="601" alt="myntra_network" src="https://github.com/user-attachments/assets/06623f54-9cac-420e-b7ed-5abdd9c355ba" />

***

# Step:1 Login to Bastion_Instance.


# Step:2 Ping to Meesho_spoke_instance via Bastioan_Instance

# Step:3 Adding .ppk key under key section in Bastion_Instance

# Step:4 Providing read and write access to the key

# Step:5 Login to Myntra_server via Bastion_server followed by ssh key.

# Step:6 Checking the hardening software which is used to create Myntra_server.

***
<img width="1361" height="555" alt="Untitled" src="https://github.com/user-attachments/assets/c4ee7a63-67a4-470b-af0d-5adc770613bb" />






