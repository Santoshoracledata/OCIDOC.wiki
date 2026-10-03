# Recreate Security List 
- Follow Steps - click on burger menu -Networking --> VCN --> Hub Network
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e7e4d7dc-5c48-4afb-9f7d-acd4b5135e64" />

***
- Click on Hub network and select subnets tab  and go to the 'public subnet-HUB_NETWORK'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9a031013-dec1-4cd6-8bf3-98f328a707e2" />

***
- click on security tab under public subnet-HUB_NETWORK which is firewall
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b6d9e72b-22d2-49f4-a493-286ae5667e6d" />

***
- Here will get a default security list under security rules here will see all the details like default port 22 and IP protocol 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f9e7fbb-c003-43e9-ad63-d8a097f683d3" />

***
Ingress Rule is incoming traffic to your network that has certain rules mandatorily.
Egress rule is outgoing traffic from your network, which is lenient in nature.

- Below details are requires to connect to putty i.e IP address , Port and SSH connection
<img width="1276" height="443" alt="sucurity list" src="https://github.com/user-attachments/assets/fe2c94d8-278f-442d-a0af-f1e1ac9dc009" />

***

- Open Putty Share login details and connect 
<img width="454" height="443" alt="puttyipport" src="https://github.com/user-attachments/assets/6a7f22cd-51da-4f03-a047-3e0fcd43cad3" />

***
- Here we are connected to putty with default login security ingrees rule
<img width="662" height="417" alt="puttylogincheck" src="https://github.com/user-attachments/assets/e4ca8142-ab08-45ea-a6ff-301563299394" />

***
- Now when we delete this security ingress rule then we can not able connect to putty will check by deleting the rules and again will check login to putty 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0dc2ce67-22e2-44c2-9909-95a531ec784d" />

***
- Here when will try to login then fatal error is coming which shows that we require the security rules to login the putty 
<img width="665" height="418" alt="fatalerro" src="https://github.com/user-attachments/assets/955a914f-699a-4462-a44f-a281601f8041" />

***
- To connect properly we add back the rules again and test the login , click on add ingress rule then add the details 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2185df5c-fac8-48bf-901a-081a1aa0af0e" />

***
- All rules are again added and finaly click on add ingress rule 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/32f437ab-a620-43e9-a4d4-5646c0aa6d0d" />
<img width="1338" height="521" alt="ruleaddedback" src="https://github.com/user-attachments/assets/69eec7d8-89b3-40c7-bc0a-d01bb575e9cd" />

***
- No we will try to connect putty with same default login details
<img width="662" height="417" alt="puttylogincheck" src="https://github.com/user-attachments/assets/7615d9a9-1d4e-40fd-a06b-51674e2c29e1" />

- Here login done succesfully with added rule

***
# Recreate route and gateways
- Go to the public subnet and on the details page, you will find route table
<img width="993" height="561" alt="defaultroutetable" src="https://github.com/user-attachments/assets/19ab2ad9-0b8d-4d3e-ae3c-38d9424e2e54" />

- click default route table for HUB_NETWORK then click on route rule
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8f31d865-b351-487e-980a-d8bba3cfb9be" />

- Then remove this rule and try to login putty again
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ecf78c52-6381-4575-86ce-53ad8dc5bb4e" />

- here route details are not available so network error is coming while login 
<img width="659" height="414" alt="network error msg" src="https://github.com/user-attachments/assets/406a2212-c86e-44a1-b547-24cf2d5d2c48" />

- Now Go to gateway tab and delete the Internet gateway add then will try to add the route then 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/606099d0-6a9e-437b-818b-f068724eef43" />

- Now try to create route rule , then there no any gateway to add a route
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/33f5cd66-c013-4b63-a4c0-6ddcd640c407" />

- Now we Can add the new Gateway and create the route again
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/81978f7c-fc73-4185-853b-dbeb8bc847f2" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/111f7e68-e3cc-46c3-bcb5-fc1ce2364dce" />

- Now go to route and add route here we will see the created gateway 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6735940d-fa51-4278-9a2f-252a27c1e24d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/92fc1820-2af6-4ca8-9023-24edd60d6fea" />

- Now try to login the putty to check gateway and route is working properly 
<img width="662" height="417" alt="puttylogincheck" src="https://github.com/user-attachments/assets/114309ba-585d-4544-97d1-36516abc359e" />

- Here Putty is working fine with opc user so all route gatway and ingress rule are working properly



***

# IN BRIEF, LAB SCENARIO AND FLOW DIAGRAM WITH PROPAR TABLE IS EXPLAINED 

<img width="1536" height="1024" alt="OCI Network Troubleshooting Lab Flowchart" src="https://github.com/user-attachments/assets/578ea51d-3acd-4ff1-8a3f-e2a7107f10de" />

   
***

                 USER / ADMIN
                     │
                     │ SSH / TCP 22
                     ▼
                 PuTTY / SSH
                     │
                     ▼
                  INTERNET
                     │
                     ▼
             INTERNET GATEWAY
                     │
                     ▼
        ┌──────────────────────────┐
        │        HUB VCN           │
        │                          │
        │     PUBLIC SUBNET        │
        │          │               │
        │    COMPUTE INSTANCE     │
        │      Public IP           │
        │          │               │
        │   ┌──────▼────────┐      │
        │   │ Security List │      │
        │   │ TCP 22 IN     │      │
        │   └───────────────┘      │
        │          │               │
        │   ┌──────▼────────┐      │
        │   │  Route Table   │      │
        │   │ 0.0.0.0/0     │      │
        │   │     → IGW      │      │
        │   └───────────────┘      │
        └──────────────────────────┘
                     │
                     ▼
              SSH CONNECTION OK


***
# Troubleshooting sequence


Step | Action | Expected result
-- | -- | --
1 | Verify SSH/TCP 22 works | ✅ Connection successful
2 | Delete TCP 22 ingress rule | ❌ SSH fails
3 | Recreate TCP 22 ingress rule | ✅ SSH works
4 | Delete 0.0.0.0/0 → IGW route | ❌ Network/SSH fails
5 | Delete Internet Gateway | ❌ Route has no valid gateway
6 | Recreate Internet Gateway | Gateway becomes available
7 | Recreate 0.0.0.0/0 → IGW route | ✅ SSH works again


***

# Brief technical note

For a public OCI compute instance, successful Internet-based SSH connectivity depends on the network path being correctly configured:

**1. Security List / NSG**
Must permit TCP port 22 inbound from the required source.

**2. Route Table**

The subnet's route table needs an appropriate route, commonly:

  
        Destination: 0.0.0.0/0
        Target:      Internet Gateway

**3. Internet Gateway**
The VCN needs an Internet Gateway attached, and the route must reference that gateway.

**4. Compute Instance**
The instance needs a reachable public IP and the operating-system firewall must also permit SSH.

So the troubleshooting chain is:


         TCP 22 allowed?
             │
             ├── NO → Fix Security List / NSG
             │
             ▼ YES
        Route 0.0.0.0/0 exists?
             │
             ├── NO → Recreate Route Rule
             │
             ▼ YES
        Internet Gateway exists & attached?
             │
             ├── NO → Recreate/attach IGW
             │
             ▼ YES
        OS firewall / SSH service?
             │
             ▼
         TEST PuTTY
             │
             ▼
        CONNECTION OK

***

# “If a public OCI compute instance is not reachable through SSH, I troubleshoot layer by layer. First I verify the TCP 22 ingress rule, then the subnet route table for the default route to the Internet Gateway, then verify that the Internet Gateway exists and is attached to the VCN. Finally, I validate the instance public IP, OS firewall and SSH service. In this lab, deleting each network component deliberately demonstrates how the connectivity path breaks and how to restore it.”

























