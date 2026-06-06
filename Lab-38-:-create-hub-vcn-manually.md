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

***

# Step 4: Create Security Lists

- Go to Hub_network
- Click Security Lists > Create Security List

<img width="1331" height="585" alt="image" src="https://github.com/user-attachments/assets/3357c429-b0ac-4717-b2c7-275686abeb87" />

<img width="1320" height="589" alt="image" src="https://github.com/user-attachments/assets/dde1e379-6a33-4523-b173-97d7b00dcdcc" />


***

- Now Click on Create Security list and add below details 

Inside Security List add name as "hub_sl"

<img width="1337" height="593" alt="image" src="https://github.com/user-attachments/assets/befe8841-db8b-4a15-be36-91cc03f8bf59" />

***

- Then go to hub_sl security list add ingress rule 

<img width="1323" height="572" alt="image" src="https://github.com/user-attachments/assets/7e479342-dfdf-4e45-a6ac-82c3bf64d381" />

***

Security Rules > Add Ingress Rules

• Ingress Rule: Allow Port 22 (SSH) ,IP Protocol TCP

• Ingress Rule: Allow Protocol ICMP

<img width="1345" height="589" alt="image" src="https://github.com/user-attachments/assets/08181205-3a79-4819-b8fa-4766312d77ab" />

***

<img width="1328" height="562" alt="image" src="https://github.com/user-attachments/assets/4f4e7845-4163-4175-abc0-894e9da39310" />

***

Security Rules > Add Egress Rules

• Egress Rule: Allow all traffic (0.0.0.0/0) out.

- Then Click on Add Egress Rule 

<img width="1324" height="581" alt="image" src="https://github.com/user-attachments/assets/00029a6d-ab68-4756-ba46-37d9edc554aa" />

***

- Egress Rule is added
<img width="1339" height="591" alt="image" src="https://github.com/user-attachments/assets/70c065ca-25d0-4b48-9d35-9a92d74146a9" />

***

# Step 5: Create the Subnets

- Gateway , routing and security list are done now we are creating actual subnets 

- Click Subnets > Create Subnet:

<img width="1339" height="528" alt="image" src="https://github.com/user-attachments/assets/810f8bfb-570d-48be-bcb2-edfd4837aaa1" />

***

1. Hub Public Subnet

• Name: Hub_public_subnet

• Subnet Type: Regional

• CIDR Block: 10.0.0.0/25

• Access Type: Public Subnet (Crucial: Do not miss this selection!)

• Route Table: Select hub_publicsub_rt

• Security List: Select hub_sl

- Last Click on Create Subnet 


<img width="1352" height="509" alt="image" src="https://github.com/user-attachments/assets/6a43ea83-b693-4406-bf9b-a2d9601cadc9" />

***

<img width="1342" height="389" alt="image" src="https://github.com/user-attachments/assets/535b93a7-305b-4606-903b-d8eecfcf4362" />

***

<img width="1342" height="588" alt="image" src="https://github.com/user-attachments/assets/2197b66e-30df-4055-a167-a75d03e44b6b" />

***

2. Hub Private Subnet

• Name: Hub_private_subnet

• Subnet Type: Regional

• CIDR Block: 10.0.0.128/25

• Access Type: Private Subnet

• Route Table:

o If you do not have a NAT Gateway, use hub_publicsub_rt (for lab purposes only).

o If you have a NAT Gateway, create a separate route table (hub_privatesub_rt) and route 0.0.0.0/0 to the NAT Gateway.

• Security List: hub_sl

- Create Subnet 

<img width="1325" height="560" alt="image" src="https://github.com/user-attachments/assets/8777aec2-ac56-4d7d-a39b-71a4e0a7ca17" />

<img width="1324" height="504" alt="image" src="https://github.com/user-attachments/assets/9c376f30-d4e2-4f48-9915-e7d94465146a" />

***
- Both Public , Private subnets are created 

<img width="1343" height="586" alt="image" src="https://github.com/user-attachments/assets/691eca3e-de47-4002-b7db-ec78e2e216ff" />

***

# Step 6: Associate Route Tables with Subnets

**Public Subnet**

1. Open Hub_public_subnet.

2. Click Edit.

<img width="1337" height="572" alt="image" src="https://github.com/user-attachments/assets/5a33dedb-931c-4640-a126-f7a88fa3fa7c" />

3. Under Route Table, select hub_publicsub_rt.

4. Click Save Changes.

<img width="1353" height="597" alt="image" src="https://github.com/user-attachments/assets/a68abb55-2a2f-4b17-928a-62a9b07bc012" />

***

**Private Subnet**

1. Open Hub_private_subnet.

2. Click Edit.

<img width="1340" height="598" alt="image" src="https://github.com/user-attachments/assets/308d288d-1498-4903-8a55-c70f41effc74" />

***

3. Under Route Table, select:

hub_publicsub_rt (if using only an Internet Gateway for the lab), or

hub_privatesub_rt (if using a NAT Gateway).


4. Click Save Changes.

<img width="1345" height="594" alt="image" src="https://github.com/user-attachments/assets/3d19e6f3-c1dd-4591-b9ac-7f7e6a69c604" />

***

# Step 7: Associate Security Lists with Subnets

Public Subnet

1. Open Hub_public_subnet.

2. Go to Security > Click on Add Security List

<img width="1329" height="602" alt="image" src="https://github.com/user-attachments/assets/2ff20965-cf66-4ef1-9f4f-cf7a97d5c71e" />

***

3. Under Security Lists, select hub_sl.

4. Click Save Changes.

<img width="1353" height="587" alt="image" src="https://github.com/user-attachments/assets/20bd39a2-b8cd-4360-a901-fed6ad86d284" />

***

<img width="1354" height="630" alt="image" src="https://github.com/user-attachments/assets/c677ffbe-fe46-4880-b8f2-289634b03e54" />

***

**Private Subnet**

1. Open Hub_private_subnet.

2. Go to Security > Click on Add Security List

<img width="1353" height="599" alt="image" src="https://github.com/user-attachments/assets/ee308f14-c164-4f46-8681-1f100308feea" />

***

# Step 8: Verify the Configuration

Public Subnet (Hub_public_subnet)

• CIDR Block: 10.0.0.0/25

• Route Table: hub_publicsub_rt

• Security List: hub_sl

• Access Type: Public


<img width="1350" height="619" alt="image" src="https://github.com/user-attachments/assets/822e0c70-66e3-46b1-b8f4-1173e3a64a7a" />

***

Private Subnet (Hub_private_subnet)

• CIDR Block: 10.0.0.128/25

• Route Table: hub_publicsub_rt (or hub_privatesub_rt)

• Security List: hub_sl

• Access Type: Private

<img width="1323" height="613" alt="image" src="https://github.com/user-attachments/assets/33b28f06-13cf-4a6f-be37-20144fec568d" />


***

# Step 9: Create Instance using Hub_network

- "Bastion_server" instance is created using bastion server and VCN "Hub_network"

<img width="1356" height="537" alt="image" src="https://github.com/user-attachments/assets/fdf3130c-15c1-4ff8-b66b-00310ab39132" />

***

# Step 10: Verify Instance Connectivity Using PuTTY

<img width="655" height="416" alt="image" src="https://github.com/user-attachments/assets/72b1f394-cd9d-449e-91da-b6fbf7626e1a" />

***

**Verify network connectivity using ping**

<img width="662" height="416" alt="image" src="https://github.com/user-attachments/assets/fd40ccc4-648d-4861-8b40-eb11aef20efc" />

***

## We have successfully created new VCN and then created "Bastion_server" instance and Connection is checked using putty successfully


























































































































































