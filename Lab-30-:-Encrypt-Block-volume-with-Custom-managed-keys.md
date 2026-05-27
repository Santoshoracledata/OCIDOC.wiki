# Encrypt Block Volume with Custom Managed Keys

**Encrypting a Block Volume with Custom Managed Keys means protecting the OCI Block Volume using encryption keys created and controlled by the Oracle OCI Vault.Instead of using Oracle Managed Keys, the user selects their own Vault encryption key for better control, security, and compliance.**

**Purpose**

• Protect stored block volume data

• Provide customer control over encryption keys

• Improve security and compliance

• Support centralized key management through OCI Vault

**Benefits**

• Full customer control over encryption

• Better security and compliance

• Key rotation support

• Centralized key management

• Secure storage protection

***

## How It Works
<img width="442" height="145" alt="blockkeyvault" src="https://github.com/user-attachments/assets/b06b97a8-3ad8-4681-bca6-28141cf02ee7" />


**OCI securely retrieves the Vault key whenever the Block Volume is accessed.**

***
# Steps to Encrypt Block Volume with Custom Managed Keys

## Step 1: 

Burger Menu -> Storage -> Block Volume

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/888b35a9-33cc-4843-b623-1770992a97a8" />

***

## Step 2 :

**Click Of "Bastion_Block" In Detail Tab -> Check for Encryption key and Click on Assign**

<img width="1335" height="510" alt="bastionblockkeyassign" src="https://github.com/user-attachments/assets/a4a67830-2751-48d0-bb21-05a1e168ef9d" />

***
## Step 3

**Then Choose vault(Test_Vault) and master encryption key(Test_Vault_Key) and Click assign**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c7027c15-8766-46b6-a102-506b3bda8702" />

**Our Key is Assign successfully to Block Volume**

<img width="1335" height="477" alt="bastionblockkeyassignfinal" src="https://github.com/user-attachments/assets/bf80a79f-4bc7-4387-8046-ee6de0b5c160" />

### We successfully assigned the custom managed key in block volume without creating any specific policy for the block volume. Because the Boot volume and the block volume are the part of of block storage. so we don't need to add any separate policy for the block volume.















































































