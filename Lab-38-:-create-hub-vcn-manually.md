# create hub vcn (Virtual Cloud Network) manually

***

# Step 1 : Create the VCN

1. Go to Burger Menu -> Networking -> Virtual Cloud Networks.

2. Select Propar Compartment, here "Hub_network_compartment".

3. Then Click on Create VCN Button

<img width="1363" height="506" alt="v1" src="https://github.com/user-attachments/assets/aabd6a42-3c77-410e-a304-0106824277fc" />

***

4. Enter Below Details:

Name: Hub_vcn

Create in Compartment: Hub_Network_compartment

IPv4 CIDR Block: 10.0.0.0/24

5. Then Click on Create VCN.

<img width="1342" height="591" alt="v2" src="https://github.com/user-attachments/assets/b0c9e718-b73e-4329-984d-0572038604b2" />

***

- Hub_network VCN  is Created under Hub_Network_compartment

<img width="1361" height="598" alt="image" src="https://github.com/user-attachments/assets/913aec55-0f88-491f-affe-722cdf83f5bd" />

***

# Step 2: Create the Gateways 

- Now to communicate this vcn(Hub_network) in intranet or on internet we require to add gateway 

- Click On Hub_network and then click on Gateway Tab 

1. Internet Gateway (IGW) - For direct public internet traffic

• Internet Gateways > Create Internet Gateway.

<img width="1352" height="624" alt="v3" src="https://github.com/user-attachments/assets/c4adcc76-0b79-4351-abe3-6203585b2176" />

***

• Internet Gateway name as  Hub_igw and click Create.

<img width="1352" height="599" alt="image" src="https://github.com/user-attachments/assets/5dff85f0-8089-44ac-a163-c336bb5d818b" />

***
- Hub_igw internet Gateway is created 

<img width="1337" height="581" alt="image" src="https://github.com/user-attachments/assets/808675c4-2475-4736-b776-eadcee397214" />

***

# Step 3: Create Custom Route Tables

- In Hub_network , select Tab Routing 

<img width="1341" height="604" alt="image" src="https://github.com/user-attachments/assets/c19f2749-563c-4348-9e34-69c8e766bd64" />

***

- Then Click on Create Route Table 
- And Give name as "hub_publicsub_rt" to route 
- Then Click on Create button

<img width="1347" height="600" alt="image" src="https://github.com/user-attachments/assets/ed3018d7-adb4-4da6-b400-2939e7dc1cf7" />

***

- Go to Route Rules. Click on Add Route Rules

<img width="1352" height="624" alt="v4" src="https://github.com/user-attachments/assets/5c68ea1b-e26d-4448-ac7a-35a89a038b35" />

***
Add the following rules:

• Target Type: Internet Gateway

• Destination CIDR: 0.0.0.0/0

• Target: Hub_igw

Click Add Route Rules

<img width="1339" height="593" alt="image" src="https://github.com/user-attachments/assets/aab06256-03b7-4b77-a519-7976741ca7cb" />


















































