
# What is a NAT Gateway in OCI?

**A NAT Gateway (Network Address Translation Gateway) in OCI (Oracle Cloud Infrastructure) allows private subnet resources to access the internet for outbound connections without exposing those resources to the public internet.**

<img width="800" height="500" alt="nat gateway" src="https://github.com/user-attachments/assets/352f3572-3e40-46a1-ad97-31d9290b33d5" /> 

***
## A Public Instance/server will directly go through the internet gateway 

<img width="800" height="500" alt="nat gatway 1" src="https://github.com/user-attachments/assets/a5d0f673-cc6a-4b6e-a0a9-5653599ed4f7" />



## Imagine your OCI network looks like this:

                    INTERNET
                       │
                       │
                ┌──────▼──────┐
                │ NAT Gateway │
                └──────┬──────┘
                       │
                Private Subnet
                       │
                ┌──────▼──────┐
                │Private VM   │
                │10.0.2.10    │
                └─────────────┘

***

### The private VM does not have a public IP.

**If the VM needs to:**

* Download OS updates
* Install software/packages
* Access an external API
* Connect to public repositories

the traffic goes:

Private VM → Route Table → NAT Gateway → Internet

# 🔹 What NAT Gateway does

**The NAT Gateway translates the private IP address of the VM into a public IP for outbound internet communication.**

                
                  Private VM
                  10.0.2.10
                      │
                      ▼
                  NAT Gateway
                      │
                      ▼
                 Public Internet


The external server sees the request as coming from the NAT Gateway's public IP, not directly from the private VM.

🔹 Important point

NAT Gateway is primarily for outbound connectivity.


Traffic | NAT Gateway
-- | --
Private VM → Internet | ✅ Allowed
Internet → Private VM | ❌ Not initiated through NAT
Private VM → Public API | ✅
Private VM → Download updates | ✅
Public user → Private VM | ❌

***

# 🔹 OCI Configuration

You normally need:

1. NAT Gateway

Created inside the VCN.

2. Private Subnet

Contains your private VM.

3. Route Table

    Add:

    Destination: 0.0.0.0/0
    Target: NAT Gateway

So the architecture becomes:

                   Internet
                    ▲
                    │
              NAT Gateway
                    ▲
                    │
             Route Table
          0.0.0.0/0 → NAT
                    ▲
                    │
             Private Subnet
                    │
              Private VM
              10.0.2.10

***

# NAT Gateway vs Internet Gateway

This is an important OCI interview question:

## Internet Gateway

* Used for resources that need direct internet connectivity.
* Typically associated with public subnets.
* Resources can have public IPs.

## NAT Gateway

* Used by private subnet resources for outbound internet access.
* Private resources don't need public IP addresses.
* Prevents unsolicited inbound internet connections.


***


# Your Hub-Spoke example

For your Myntra private instance scenario, you could use:

                  INTERNET
                     │
                     ▼
                NAT Gateway
                     │
              Myntra VCN
                     │
              Private Subnet
                     │
              Myntra VM
             10.x.x.x Private IP


***

# What is NAT Gateway and how does it work?

**NAT Gateway is a managed OCI gateway that provides outbound Internet access to resources in a private subnet without assigning public IP addresses to those resources. We configure a default route, 0.0.0.0/0, pointing to the NAT Gateway in the private subnet's route table. When a private resource sends traffic to the Internet, the NAT Gateway performs address translation and forwards the traffic. It is mainly used for outbound connectivity such as downloading packages, software updates, and accessing external APIs, while keeping the private resources from being directly exposed to the Internet.**


***

# How to Add Nat Gateway 

## Step 1 : Login to the Private Instance (Myntra_server)

**Since the instance is in a private subnet and does not have a public IP, we cannot connect to it directly from the Internet.We will connect through a Bastion/Jump Host.First, login to the Bastion Host. From the Bastion Host, connect to the Private Instance.**


            ssh -i <private-key> opc@<private-instance-private-ip>

***

## Step 2: Test Internet Connectivity

**After logging into the Private Instance, test the current Internet connectivity.**

      
      ping google.com

<img width="477" height="45" alt="11" src="https://github.com/user-attachments/assets/b0ee88df-9867-4b64-a777-376919d7324b" />


**The ping request is not successful, and no response is received from google.com**


***

## Step 3: So To connect with Extenral World i.e Internet We Have to Create a Nat Gateway 

**Name**: Myntra_natgateway

**Compartment**: Create in Compartment : Myntra_Network_Compartment

**There are two IP address option always go with**
1. An Ephemeral Public IP is a temporary public IPv4 address that you can assign to an OCI resource such as a compute instance.

2. Where as A Reserved Public IP in OCI is a public IPv4 address that you can reserve in your tenancy and keep for future use. Unlike an ephemeral public IP, it is not automatically released when you stop or terminate the associated resource, depending on how you manage it.


<img width="1345" height="595" alt="create natgatway" src="https://github.com/user-attachments/assets/4dd28a89-b0fc-44c7-a9bd-71e83b919411" />


***

# After Creation of Nat Gateway Instantly a Public IP is assigned to That Gateway to Communicate with Internet 

<img width="1335" height="527" alt="nat created" src="https://github.com/user-attachments/assets/2ec3c76e-efe3-4163-86f9-193d550fb09f" />


***

## Step 4 : Create Route To Reach Internet Vie Nat Gateway through Private Server (Myntra_server)

**Here Destination cidr we select 0.0.0.0/0 **

**What does 0.0.0.0/0 mean?**

**In OCI networking, 0.0.0.0/0 means "ALL IPv4 addresses" or "any IPv4 destination."**

**It is called the default route or default destination.**


            0.0.0.0/0 = Anywhere / Everyone / Any IPv4 destination


<img width="1339" height="585" alt="route for natgateway" src="https://github.com/user-attachments/assets/dcae4799-38c8-427e-a4af-57767ae153f1" />

<img width="1309" height="589" alt="111" src="https://github.com/user-attachments/assets/a3e7d06a-2375-4dfd-813a-911102d386b3" />

***

## Step 5: ping google.com

           ping google.com


<img width="643" height="286" alt="ping" src="https://github.com/user-attachments/assets/73f57a0f-2dfc-4447-851d-e30e7ae2d65b" />

***

## Step 6 : Install a Package to Verify Outbound Connectivity

**To further verify that the Private Instance has outbound Internet connectivity through the NAT Gateway, install the nmap package.**


       yum install nmap -y

<img width="653" height="414" alt="01" src="https://github.com/user-attachments/assets/731f0d0d-c751-48a6-ae58-58451d57fd73" />


***


## Step 7 : Now We add Route and Nat Gateway to Connect with internet and Here we download Telnet on Private Instance 

<img width="436" height="93" alt="12" src="https://github.com/user-attachments/assets/4a322857-da20-436b-86ff-e1ac2091997e" />



***
# Flow OF Nat Gateway Working

        Private Instance
          ↓
          ↓    Before NAT
          ↓
       Ping Failed ❌
          ↓
          ↓
      Create NAT Gateway
          ↓
          ↓
      0.0.0.0/0 → NAT Gateway
          ↓
          ↓    
     Ping Success ✅
          ↓
          ↓
     yum install nmap
          ↓
          ↓
    Package Installation Success ✅

***

## Question: How does OCI resolve conflicting routes?

OCI uses the Longest Prefix Match technique to resolve conflicting routes. When multiple route rules match the same destination, OCI selects the most specific route, meaning the route with the longest prefix.


For example, in our Route Table:

    10.0.0.0/25 → hub_drg
    0.0.0.0/0   → nat_gw

If the destination is 10.0.0.10, both routes technically match. However, 10.0.0.0/25 is more specific than 0.0.0.0/0, so OCI sends the traffic through the DRG.

For Internet traffic such as 8.8.8.8, the specific 10.0.0.0/25 route does not match, so OCI uses the default route:

         8.8.8.8 → 0.0.0.0/0 → NAT Gateway


In short more specific route wins.

Example:

     /25  >  /16  >  /8  >  /0

Example of route selection using Longest Prefix Match in OCI Route Table.

<img width="1351" height="571" alt="1111" src="https://github.com/user-attachments/assets/6ca51de2-841c-4522-917e-2fb9e75343ae" />
























