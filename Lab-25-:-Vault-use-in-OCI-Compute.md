# what is vault in OCI
OCI Vault is a secure service used to store, encrypt, and manage sensitive information for OCI resources like Compute instances and applications.


**It is mainly used for:**

• Encrypting data

• Managing keys securely

• Rotating keys

• Protecting passwords, tokens, and certificates

***

### Usage Of Vault in OCI
In cloud environments, data security is very important so OCI Vault helps organizations for :

• Protect sensitive data

• Meet security compliance requirements

• Control access to encryption keys

• Reduce risk of data theft


***

### Advantages of Vault in OCI Compute

• Improved security

• Centralized secret management

• Safe encryption

• Supports compliance requirements

• Prevents hardcoded passwords

• Easy key rotation

• Better control over sensitive data

***

### Components of OCI Vault

**1. Vault : A Vault is the main secure container used to store**

• Encryption keys

• Secrets

• Certificates

It acts like a secure locker inside OCI.

**Main Purpose**

 Centralized security management

• Protect sensitive information

• Store encryption resources securely

## Types of Vaults

**Default Vault**

• Shared infrastructure

• Lower cost

• Suitable for normal workloads

 **Virtual Private Vault**

• Dedicated HSM partition

• Higher security

• Used for enterprise workloads

***

**2. Master Encryption Key (MEK)**

The Master Encryption Key is the primary key used to protect other keys and secrets.

Purpose

• Encrypt data encryption keys

• Centralized encryption control

• Stronger security architecture

It is one of the most important security components inside Vault.

***

**3. Data Encryption Key (DEK)**

A Data Encryption Key is used to encrypt actual application or storage data.

**Working**

• DEK encrypts the data

• MEK encrypts the DEK

This process is called Envelope Encryption

**Benefit**

• Faster encryption

• Better performance

• Improved security

***

**4. Secrets**

Secrets are sensitive values stored securely inside Vault.

**Examples**

• Database passwords

• API keys

• SSH keys

• Tokens

• Certificates

**Purpose**

• Avoid hardcoding passwords in applications

• Securely manage confidential information

Applications can retrieve secrets securely during runtime.

***

**5. Key Versions**

Each encryption key can have multiple versions.

**Purpose**

• Key rotation (replacing new key with older one)

• Security improvement

• Compliance requirements

Older encrypted data can still work while new data uses the latest key version.

***

## Keys in vault

In Oracle OCI Vault, encryption keys are mainly divided into two types:

- Symmetric Keys

- Asymmetric Keys

Both are used for security and encryption, but their working process is different.

### 1. Symmetric Key

A Symmetric Key uses the same key for encryption and the same key for decryption.

**Example**

• You lock a box using one key

• The same key opens the box

That is symmetric encryption.

**OCI mainly uses:**

• AES (Advanced Encryption Standard)

AES-256 is widely used because it provides stronger security.

***

### 2. Asymmetric Key

An Asymmetric Key uses one key for encryption and another key for decryption

**These are called:**

• Public Key

• Private Key

Key | Purpose
-- | --
Public Key | Encrypt data
Private Key | Decrypt data

**Example**

• A mailbox has a slot open to everyone

• Anyone can put letters inside

• But only the owner has the private key to open it

That is asymmetric encryption.

OCI Vault Asymmetric Algorithms

**OCI supports:**

• RSA keys

• ECDSA keys

**Difference between symmetric and asymmetric keys**

Symmetric Key | Asymmetric Key
-- | --
Uses one key | Uses two keys
Same key encrypts and decrypts | Public key encrypts, private key decrypts
Faster encryption | Slower encryption
Less secure during key sharing | More secure
Best for large data encryption | Best for authentication and secure communication
Uses AES algorithm | Uses RSA algorithm
Low CPU usage | High CPU usage
Does not support digital signatures | Supports digital signatures


## OCI Vault Architecture

<img width="227" height="210" alt="vault architecture" src="https://github.com/user-attachments/assets/a46b7024-e871-4589-bf72-d2df19af169d" />

***

### Oracle Managed Keys and Customer Managed Keys

**Oracle Managed Keys**

 - Oracle Managed Keys are encryption keys automatically managed by Oracle OCI. OCI handles key creation, storage, security, and rotation. They are easy to use and require less management, but customers have limited control over the keys.

**Customer Managed Keys**

 - Customer Managed Keys are encryption keys created and controlled by the customer using OCI Vault. Customers manage key access, rotation, and security policies. They provide higher control and security but require more management effort.

***

## IAM Security with Vault

Access to vaults is controlled using IAM policies.

**Example policy:**

- "Allow group SecurityAdmins to manage vaults in compartment Finance"

**Only authorized users can:**

• Create keys 

• Delete keys 

• Use secrets 

***

## Steps to Create Vault in OCI

**Step 1 - Go to Burger Menu → Identity & Security → Key management → Vault**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cca79e0d-3b4b-4644-bfd2-996d68bd5178" />

***

## Step 2 — Select Compartment

- Select compartment "Hub_compute_and_storage_compartment" and click on create vault button

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/aeb5d144-071d-423e-837f-9a0b2fb589b5" />

***

## Step 3 — Enter Vault Details

- Check the selected propar compartment and give the name to the Vault here we will give  "Bastion_vault" and click on Create Vault 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/da2855c9-97c0-4e6c-8312-211b55a21ba5" />


***

- vault is created with named "Bastion_vault"

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b17131b4-283f-480e-a73e-9853d695ad06" />

***

## Step 4 — Create Encryption Key

- Now Click on "Bastion_vault" and click on "Master encryption keys " tab and click on "Create Key" Button

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/10cc8762-9b9d-4319-ad38-d08910227a5f" />

***

##  Step 5 — Enter Key Details

**Provide:**

- Protection Mode (HSM or Software)

- Name as "Bastion_vault_key"

- Key Shape: Algorithm (AES or RSA)

- Key Shape: Length (128 bits, 192 bits, 256 bits)

Then Click “Create Key”

<img width="1296" height="516" alt="create_key" src="https://github.com/user-attachments/assets/1a08aa69-2f02-4e35-8111-bdc4ed24f03a" />

***

- "Bastion_vault_key" is created 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1c11c600-fa10-426a-bf49-a5797e7ba957" />

***

##  Key Protection Modes in OCI Vault

### 1. Software-Protected Keys

**Storage**: Keys are protected using software within OCI Vault.

**Security Boundary**: Relies on OCI’s operating system and application-level protections.

**Performance**: Lower cost, easier to provision, suitable for dev/test workloads.

**Compliance**: Not FIPS-certified; best for non-critical or non-regulated workloads.

**Use Cases:**

Development and testing environments

Applications with moderate security needs

Cost-sensitive projects

### 2. HSM-Protected Keys

**Storage**: Keys are generated and stored inside FIPS 140-2 Level 3 certified HSMs.

**Security Boundary**: Keys never leave the HSM in plaintext; all cryptographic operations happen inside the hardware.

**Tamper Resistance**: Physical protections against intrusion or tampering.

**Compliance**: Meets strict regulatory requirements (finance, healthcare, government).

**Performance**: Hardware acceleration for cryptographic operations.

**Use Cases**:

Production workloads with sensitive data

Compliance-driven industries

Applications requiring strong root of trust (SSL/TLS, code signing, payment systems)

**Comparison Table**

<img width="695" height="579" alt="comparisontable" src="https://github.com/user-attachments/assets/9ba1bb21-97c5-4bcf-8a80-b45d1bc2a4e8" />

***

## OCI Key Shape Algorithms

- In Oracle Cloud Infrastructure (OCI), every key in OCI Vault has a key shape — a combination of algorithm and length that defines how cryptographic operations are performed. Understanding these shapes is essential for designing secure and compliant cloud architectures.

### 1. AES (Advanced Encryption Standard)

**Type**: Symmetric encryption

**Lengths**: 128, 192, 256 bits

**Use Cases**:

Encrypting data at rest (Object Storage, Block Volumes, Databases)

Fast, efficient encryption/decryption

**Notes**:

Keys are used for both encryption and decryption.

AES‑256 is recommended for high‑security workloads.

***

### 2. RSA (Rivest–Shamir–Adleman)

**Type**: Asymmetric encryption

**Lengths**: 2048, 3072, 4096 bits

**Use Cases**:

Encrypting small data (e.g., symmetric keys)

Digital signatures and certificate management

**Notes**:

Public key encrypts; private key decrypts.

Larger key sizes increase security but reduce performance.

***
### 3. ECDSA (Elliptic Curve Digital Signature Algorithm)

**Type**: Asymmetric (elliptic curve)

**Curves Supported**: P‑256, P‑384, P‑521

**Use Cases**:

Digital signatures

Lightweight cryptography for mobile and IoT

**Notes**:

Provides strong security with smaller key sizes.

Ideal for performance‑sensitive applications.








































































































































