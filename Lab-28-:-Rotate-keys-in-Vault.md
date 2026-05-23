# Rotate keys in Vault

- Key Rotation in Oracle OCI Vault is the process of creating a new version of an existing encryption key while keeping the same key resource active. It improves security by reducing the long-term use of a single key. After rotation, new data is encrypted using the latest key version, while older encrypted data continues to work normally without affecting applications or services.

***

# What is Key Rotation?

**Key Rotation means:**

• Creating a new version of an encryption key

• Making the newest version active

• Continuing support for older encrypted data

**Instead of deleting the old key, OCI Vault creates:**

Version 1

Version 2

Version 3

Each version belongs to the same master key resource.

## Purpose of Key Rotation

• Improve security

• Reduce long-term exposure of keys

• Protect against compromised keys

• Meet compliance requirements

• Follow enterprise security standards

Organizations rotate keys regularly to minimize damage if a key is leaked or attacked.

## Why Key Rotation is Important

**If one encryption key is used for many years:**

• attackers get more time to target it

• security risk increases

• compliance requirements may fail

Rotating keys regularly limits how long a key is active.

**Example Without Rotatio**

Same Key Used for 5 Years ↓ Higher Risk if Key Leaks

**Example With Rotation**

Year 1 → Version 1

Year 2 → Version 2

Year 3 → Version 3

Risk is reduced because newer keys replace older ones.

**How Key Rotation Works in OCI Vault**

OCI Vault uses key versioning.

## When rotation occurs:

• OCI creates a new key version

• The newest version becomes active

• Old versions remain available for decryption

Complete Rotation Flow

Application ↓ OCI Vault ↓ Key Version 1 → Old Data

Key Version 2 → New Data ↓ Encrypted Storage

***

## Key Versioning

OCI Vault does not usually replace or delete the old key during rotation.

Instead:

• Multiple versions are maintained

• New encryption uses latest version

• Old encrypted data uses previous versions

This ensures:

• no data loss

• no application downtime

• backward compatibility

***

## Types of Key Rotation in OCI Vault

### 1. Manual Key Rotation

In manual rotation:

• Administrator rotates the key manually

The admin:

• opens the Vault

• selects the key

• creates a new version

**Advantages of Manual Rotation**

• Full administrative control

• Suitable for planned maintenance

• Better for sensitive environments

**Disadvantages of Manual Rotation**

• Requires manual effort

• Risk of human error

• Rotation may be forgotten

### 2. Automatic Key Rotation

OCI automatically rotates keys based on a schedule.

**Example:**

Every 90 Days

OCI creates new versions automatically.

**Advantages of Automatic Rotation**

• Improves consistency

• Reduces manual effort

• Helps compliance

• Better security practice

**Disadvantages of Automatic Rotation**

• Less manual control

• Requires proper monitoring

**OCI Services That Use Key Rotation**

**OCI Vault integrates with:**

• Block Volume

• Boot Volume

• Object Storage

• Databases

• File Storage

• Kubernetes Secrets

• OCI Functions

**Security Benefits of Key Rotation**

**1. Reduces Key Exposure**

Keys are not used forever.

**2. Limits Damage from Compromise**

If an old key leaks:

• future encryption uses newer keys

**3. Improves Compliance**

Supports standards like:

• PCI-DSS

• HIPAA

• ISO

• Enterprise security policies

**4. Better Security Lifecycle Management**

Regular rotation improves overall encryption hygiene.

***

### What Happens After Rotation?

**Existing Data**

Old encrypted data still uses old version for decryption

**New Data**

New encryption operations use newest key version

### Common Key Rotation Schedule

**Organizations commonly rotate keys:**

• Every 30 days

• Every 60 days

• Every 90 days

• Every 180 days

• Annually (depending on security policy)

**Benefits of Key Rotation**

• Stronger security

• Better compliance support

• Reduced attack risk

• Secure encryption lifecycle

• Improved key management

**Difference Between Key Rotation and New Key Creation**

Key Rotation | New Key Creation
-- | --
Creates new version | Creates completely new key
Same key resource | Different key resource
Maintains compatibility | May require application updates
Recommended for regular security updates | Used for new workloads

***
## Steps to Rotate Keys in OCI Vault

Step 1: Open the vault where we want to create key rotation

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6f1b45a0-4b64-4680-86a1-407cdf72d0e0" />

***

Step 2: Go to "Master Encryption Keys" tab 

Select the key you want to rotate

Click on 3 dots ( … )

Click on rotate key

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/119334dc-d89a-4370-9815-db9d40277f75" />

***
- Then click on Confirm "Rotate Key" button
 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/58e70261-07be-4306-a318-9b6c5e83c5c6" />

***

## Step 3:

Create New Version

OCI automatically creates a new key version

Verify the latest key version status is:


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b2e733de-bbd4-4e19-9696-2b14891e20cb" />

**New Key Is Enabled Now**


















































