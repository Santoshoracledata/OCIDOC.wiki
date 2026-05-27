# Encrypt Boot volume with Custom managed keys

A Boot Volume in Oracle OCI is the primary storage disk attached to a Compute Instance.

**It contains:**

• Operating System

• System files

• Installed applications

• Boot data

To improve security, OCI allows Boot Volumes to be encrypted using encryption keys stored in OCI Vault.

**When Vault-based encryption is used:**

• OCI stores the encryption key securely inside OCI Vault

• The Boot Volume data is encrypted at rest • OCI securely retrieves the key whenever the Compute Instance starts

This helps protect sensitive system data from unauthorized access.

Why Encrypt Boot Volume using OCI Vault?

• Improve data security

• Protect operating system files

• Centralized encryption key management

• Better access control using IAM policies

• Support key rotation and auditing

• Meet enterprise security requirements

## How It Works

<img width="308" height="165" alt="architch111" src="https://github.com/user-attachments/assets/fc38e732-03e1-4009-9eb9-55a320179900" />

**Whenever the instance boots:**

• OCI accesses the encryption key from Vault

• Boot Volume is decrypted securely

• Instance starts normally

***

# Steps to Encrypt Boot Volume using OCI Vault Key

## Step 1
- **Click on Burger Menu -> Compute -> Instances -> Click on Bastion-server**
- **Here we will first select particular instance where we are going to add vault key , We are selecting a instance "Bastion Server"**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/295f6d1f-180a-441c-a250-94ad9b409f08" />

***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/286e6bea-e61d-42a9-a564-aaf9d800ab7a" />

***

## Step 2
- **Click on Storage Tab and Again select Bastion-server(Boot volume)** 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3f0d6c99-2568-4c65-8ff7-dc85b82ac4b2" />

***
## Step 3
- **Inside Boot Volume , In Detail Tab Check Encryption Key and click on Assign**

<img width="1332" height="472" alt="assignkeys" src="https://github.com/user-attachments/assets/68979ac6-392e-486a-afef-3f016a6d1e0f" />

***

## Step 4
- **Assign master encryption key Select particular Vault compartment (Hub_compute_and_storage_compartment) and Vault (Test_Vault)**

<img width="1338" height="459" alt="assign master key" src="https://github.com/user-attachments/assets/8204248d-3d0a-4690-8e73-363148e85d6c" />

***

- **When We click on Assign Button Error will occur "API ERROR : Could not find kms key or lack of permission"**

- **Here We are trying buld a connection between two oci service and hence we require a policy to assign a service**

<img width="1327" height="539" alt="api error" src="https://github.com/user-attachments/assets/80ab225a-4788-4415-b520-476b1e49dc8c" />

***
## Step 5 

**Go to identity & security → policies and Select compartment and Click on create policy**

<img width="1335" height="549" alt="policy" src="https://github.com/user-attachments/assets/588d84d2-f252-43ad-b31a-aca0ad0ae732" />

***
**Then give Below Details for policy :**

**Name - "Bastion_server_Vault_Policy"**

**Description - "Policy for Bastion Server Vault Keys"**

**Choose compartment - "Hub_compute_and_storage_compartment"**

**Write policy As** -  "allow service blockstorage to use keys in compartment Hub_compute_and_storage_compartment"

**Then Click on Create**
<img width="1356" height="547" alt="createpolicy" src="https://github.com/user-attachments/assets/94241b3b-6e33-4b4c-a820-44724ac40cd2" />

***
- After Creating Policy we can assign keys to Boot Volume 

<img width="1329" height="409" alt="assigkeyafter policy" src="https://github.com/user-attachments/assets/eb9434db-ef44-4470-8513-6b81a6f2b47e" />

- **Now Keys are Attached to Boot Volume Successfully**
***

<img width="1335" height="494" alt="final key assign to boot" src="https://github.com/user-attachments/assets/cc2d56d9-1b21-422b-a1fb-16d80fd94a74" />






















































































