#  what is OCI cloud shell
- OCI Cloud Shell is a free, web-based terminal integrated directly into the Oracle Cloud Infrastructure (OCI) Console, providing a pre-authenticated environment with the OCI CLI, Terraform, and other development tools. It provides 5GB of persistent storage for the home directory and enables developers to manage, test, and deploy resources directly from their browser.

***
 ## Key Features of OCI Cloud Shell

- No Installation Required: Access a pre-installed, pre-authenticated Linux Bash shell (Oracle Linux) instantly.
- Persistent Storage: You get 5GB of storage in your $HOME directory, which remains available across sessions, though it is removed if idle for over 6     months.
- Pre-installed Tools: Includes OCI CLI, Terraform, Ansible, Git, Docker, Kubernetes tools (kubectl, helm), and Java (GraalVM).
- Pre-Authenticated: The CLI automatically inherits your Console login credentials, so no manual configuration of API keys is needed to start interacting with services.
- Code Editor: Includes a rich, in-console IDE for editing and updating code

***
## Common Use Cases
- OCI CLI Commands: Instantly run queries like oci compute instance list.
- Terraform Automation: Manage, plan, and apply Terraform scripts without setting up a local machine.
- Kubernetes Management: Connect to and manage Container Engine for Kubernetes (OKE) clusters.
- Functions Development: Create, build, and deploy serverless applications

## Requirements
- Permissions: You need the appropriate IAM policies granted to your user profile to use Cloud Shell, typically via a policy allowing use cloud shell.
- Networking: Appropriate security policies (like Network Security Groups) are required to connect to specific OCI resources.

***
## OCI Cloud Shell is used to:

- Manage OCI resources
- Run OCI CLI commands
- Execute scripts
- Work with Terraform
- Access Kubernetes clusters
- Automate cloud tasks
- Troubleshoot OCI resources
- Perform DevOps activities

***
# How to Access the OCI Cloud Shell

- Login to OCI Cloud, OCI CONSOLE on top right corner Click On ****Developer Tool icon**** and select ****Cloud Shell****
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f0af3004-3129-441f-a22f-6a8cf174a327" />

***
- After Login We get below window 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2fe26b1-cb36-4258-ab4a-e300edbf00e7" />

***
- On Left top of Cloud shell we have a ****Network**** Menu. 
- Here Types are Networks are 

1. Public Network (Default)

 - Cloud Shell connects through the public internet. It behaves like a normal internet-connected machine.

2. OCI Service Network

- This network mode allows Cloud Shell to privately access OCI Services without using the public internet. It uses OCI internal backbone network.

3. Private Network Definition List

 - This option allows us to use predefined private network configurations. OCI administrators can create reusable private network definitions.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/10d864bd-3839-4d4e-9e11-51710cd9f9dc" />

***
- Here We are going to create a Private network 

Click on Create private network definition
Then give name to network
Choose compartment for VCN
Choose compartment for Subnet
Choose Subnet (Public or Private)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a602951e-dd8b-41d4-bf16-b7b918747404" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ce02f178-6f81-47eb-a422-b1f56632702c" />

***
- Then click on create Private Defination Button , then give name as bastion and select appropriate networks and clickon create

<img width="1366" height="768" alt="cloudshell" src="https://github.com/user-attachments/assets/9b68e341-58e3-4bca-a64f-7eb7e661453a" />

***
- Then Newtwork Is created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f29d8874-14ce-42c9-86e4-2fbc744689f3" />

***
- After Creating this network we can use this network by on right side click on three dots and select and use as active network
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e3fbe82d-50b4-4ed4-aa18-677bbdcd9a11" />

- After selecting view details we get all details 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/82454e59-0ff9-4edd-b44e-c4d935dc9d70" />

***
4. Ephemeral Private Network Setup 
- “Ephemeral” means temporary. This creates a temporary private network connection for the current Cloud Shell session.

***
- We will create a test directory and create abc.txt file under the directory. And we will download the sample.txt file using Cloud Shell.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1b339197-beb9-4cfa-a93b-c6ab4420c820" />

- Here we created a directory test and under that created a abc.txt file and here we are downloading this file 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/93e59269-ec79-4743-8310-f0f0786a7e4f" />

***
