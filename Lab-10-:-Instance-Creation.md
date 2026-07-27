# Instance Creation

- An OCI (Oracle Cloud Infrastructure) instance is a compute host—virtual machine (VM) or bare metal server—used to run applications and workloads in the cloud. Instances provide secure, resizable compute capacity (CPUs, memory, storage) and are provisioned within minutes via the console, API, or CLI, with options for Linux or Windows operating systems.

## Key Aspects of OCI Instances

### Instance Types:

- Virtual Machines (VMs): Runs on top of bare metal hardware with a hypervisor, ideal for most applications.
- Bare Metal (BM): A dedicated physical server providing direct hardware access for high performance and strong isolation.
- Dedicated VM Host: A single-tenant dedicated server where you can launch VMs.
- Container Instances: Serverless compute for running containers directly without managing servers.

###  Key Features: 

- Instances include OCPUs (Oracle CPUs), block volumes for storage, networking (VNIC), and boot volumes.
- Management: You can create, start,    stop, terminate, and attach/detach volumes to instances.
- Security: Access is managed through SSH (Linux) or Remote Desktop (Windows).

### Management: 
- You can create, start, stop, terminate, and attach/detach volumes to instances

### Security:
- Access is managed through SSH (Linux) or Remote Desktop (Windows).

<img width="660" height="582" alt="Insatnce in OCI" src="https://github.com/user-attachments/assets/e4908309-129e-4200-9e85-9a0d7171b824" />

***
# Steps to create Instance

- click on Burger menu go to compute menu and select Instances 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/01e34d0c-ff14-4af5-b8c0-af2dad547093" />

***
- In Applied filters select compartment Hub_compute_and_storage_compartment
- Then Click on Create Instance button

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/22eca5f0-33af-43d0-8000-38629fa766fb" />

***

- give basic information instance name here instance name is Bastion-Server and compartment name is Hub_compute_and_storage_compartment
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/af9e9ea3-7da6-4dd5-80a2-fc502c56f649" />

***
- select placement as that is AD (Avaibility domain) here AD1 is selected by default keep as it is 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/72108d8f-3293-452a-aaa0-1b960398c3bd" />

***
- Click on Advance Option and select capacity type as on-demand-capacity , first option 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/99fdc743-8006-4e19-9ff7-5170e3a38725" />

***
- Below Capacity type option fault domain (FD) drop down is there keep that as it is 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1a6aa993-bf9c-4bf8-8eae-91a42ee8bbf4" />

***
- Then Select A shape is a template that determines the number of CPUs, amount of memory, and other resources allocated to an instance. The image is the operating system that runs on top of the shape. then click on change image button
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/889c317b-d176-4526-896f-c3a2eb248d21" />

***
- select oracle linux first image 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/935f36c0-ee62-472a-94dc-e7cca3532fe8" />

***
- Then again below OS image , Select Particular compartment here Hub_compute_and_storage_compartment is selected 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/925ed819-3637-4d7b-80e8-fe28aca90150" />

***
- Here Oracle Linux 9 OS is selected (Here Always select a version previous version of latest one for example here oracl Linux 10 is version is also showing that is the latest one but we prefer below that latest one here Oracle linux 9 is used ) then clicl select Image button at last 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3f7b8a49-2868-4d73-a13a-632eed66aa13" />

***
- Then Click on change shape button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/49b32532-2a1c-4f38-86d8-b997a25e1133" />

***
- Then select virtual machine(A virtual machine is an independent computing environment that runs on top of physical bare metal hardware.) shape series is AMD (Flexible OCPU count. Current generation AMD processors.)
***
- Then select shape name as VM.Standard.E5.Flex
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a0ff2c3f-91fa-4314-b3b0-4a25cf3ed3e6" />

***
- Then Select Number of OCPUs size to 2 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2d6b33dd-f610-42c3-8774-fe86cabeb6c6" />


***
- Then Keep advance option as it is 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7d8be28c-a578-479c-abd5-4034ca8de478" />

***
- Then Click on Next Button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/610c7cb7-be69-46f0-be74-a91f257b23dc" />

***
- Then Keep Security tab as it is and click om networking , select primary network as Select existing virtual cloud network and virtual cloud network compartment as hub_network_compartment 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6ce0f745-3e01-4f70-97d7-665d37a13c46" />

***
- Then Select Existing Subnet that is public subnet-HUB_NETWORK (regional) under subnet compartment (Hub_Network_compartment)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/79a1dabb-173f-4ed9-baac-e6473aa1ae14" />

***
- Then Private IPv4 address assignment keep as Automatically assign private IPv4 address
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5679cae3-7e0c-4a46-badc-27b5c37ba290" />

***
- Then Public IPv4 address assignment keep that button is always activated 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b17144ac-f40b-4fd2-85a7-efbbe2322b7b" />

***
- Then Add SSH keys then select generate a key pair for me and download public key and private key (Download the private key so that you can connect to the instance using SSH. It will not be shown again.) Then click on next 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3374ee15-9425-4d7c-9a8a-8346452f035f" />

***
- Then click on boot volume increase bot volume size to 100 GB Then click next 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9911c927-ce17-4a1c-b21e-0bf1913870c9" />

***
- Then Finally Click on Create button, Then Open Puttygen app and upload private key to convert it to ppk format and save it that key is used to login VM server whnever we want to connect to Virtual Machine 
<img width="605" height="473" alt="puttygenppkkey" src="https://github.com/user-attachments/assets/20dd2af1-4c6d-49c1-a918-6de93994027a" />

***
- Then Open Putty paste IP at host name as 130.61.129.46
<img width="451" height="441" alt="ipofvm" src="https://github.com/user-attachments/assets/1c782f48-b338-4871-99d0-5303375c0aea" />

***
- Then go to connections -> SSH -> Auth -> credentials as browse PPK Key then click on open button 
<img width="453" height="443" alt="uploadppkkey" src="https://github.com/user-attachments/assets/0b6908d8-c16e-41a2-bb19-22e4ecb2ae69" />

***
- Then we will check our server via some linux commands 
<img width="667" height="426" alt="server connection in putty" src="https://github.com/user-attachments/assets/42c34389-e4f0-4344-8312-27b12f1d8545" />





















































































































***
