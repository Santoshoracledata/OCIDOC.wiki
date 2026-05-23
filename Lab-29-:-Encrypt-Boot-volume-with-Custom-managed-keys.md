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























