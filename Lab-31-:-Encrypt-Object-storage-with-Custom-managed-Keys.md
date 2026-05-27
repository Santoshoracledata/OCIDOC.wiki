# Encrypt Object storage with Custom managed Keys

-**Encrypting Object Storage with Custom Managed Keys means protecting files and objects stored in Oracle OCI Object Storage using encryption keys created and controlled by the user through OCI Vault.Instead of using Oracle Managed Keys, the user selects their own Vault encryption key to secure the stored objects.**

**Purpose**

• Protect stored files and objects

• Provide customer control over encryption keys

• Improve security and compliance

• Centralize encryption management using OCI Vault

**Benefits**

• Full customer control over encryption

• Better security and compliance

• Secure object protection

• Centralized key management

• Supports key rotation

### How It Works

<img width="371" height="159" alt="abcd" src="https://github.com/user-attachments/assets/d870728b-485e-4b5a-9257-5cd45f2311fe" />

**Whenever the object is accessed, OCI securely retrieves the key from Vault to decrypt the data.**

***
# Steps to Encrypt Object Storage with Custom Managed Keys

## Step 1 :

**Go to Storage → Object Storage → Buckets**

<img width="1313" height="461" alt="aa1" src="https://github.com/user-attachments/assets/3a5e3f3c-e0a3-4dc0-a2ee-87d6692c3faa" />

***

## Step 2 : Create a new bucket or open an existing bucket.(Here Select on Bastion_Bucket)

<img width="1320" height="509" alt="aaa1" src="https://github.com/user-attachments/assets/90001ff0-f482-49ba-954e-b87be0f2d45e" />

***

## Step 3 : Check for Encryption key and Click on Assign
<img width="1312" height="446" alt="aa11" src="https://github.com/user-attachments/assets/eb4932f7-3db8-466e-be8e-5f5b1189c256" />

***

## Step 4 : Then Assign master encryption key vault and encryption key
<img width="1320" height="523" alt="1122" src="https://github.com/user-attachments/assets/f365293f-e78e-47c3-b3a7-538c734744fc" />

**Here Policy Error is coming because to interact between to services we need to write policies**

***

## Step 5 : Assign policy

* Create new policy or click on the existing policy. Here we have policy for vault service. So wee add policy statement only.

* Click on policy and Go to Statements

* Click on Edit Policy Statements

* Below is the policy statement

"Allow service objectstorage-eu-frankfurt-1 to use keys in compartment Hub_compute_and_storage_compartment"

And click save changes

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1da65dd4-ca99-4e9b-9345-fe5020d43349" />

**- Policy Added Successfully**

***
## Step 6: 

- Now try again to add vault key 

<img width="1315" height="395" alt="a1a1" src="https://github.com/user-attachments/assets/d0de3989-c1ab-48d8-84fa-2251f32b1fbf" />

***

**Custom Key is Assign successfully to Object Storage Bucket**

<img width="1298" height="503" alt="11final1" src="https://github.com/user-attachments/assets/275050b7-97e7-4437-aed7-2957f8d745bb" />













































