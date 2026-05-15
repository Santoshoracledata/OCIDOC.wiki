# Object storage configuration
- OCI object storage is a highly scalable, durable, and low-cost storage service designed to store large volumes of unstructured data (such as videos, logs, and backups) in a flat, non-hierarchical structure.


***
## Components

- Objects: The basic unit of storage, consisting of the data itself, its metadata (descriptive information), and a unique identifier.

- Buckets: Logical containers used to organize and group objects within a region.

- Namespace: A top-level container assigned to each tenancy that spans all compartments within a region, ensuring unique bucket names within that namespace

***
## Key Features

-Scalability & Durability: Offers virtually unlimited capacity and "11 nines" (99.999999999%) of data durability by redundantly storing objects across multiple servers and domains.

- Storage Tiers:

Standard (Hot): For data requiring frequent and immediate access.

Archive (Cold): A cost-effective option for rarely accessed data that must be preserved long-term.

Accessibility: Accessible via the OCI Console, CLI, SDKs, and REST APIs.

Security: Data is encrypted by default both at rest and in transit, with fine-grained access control managed through IAM policies.

Advanced Management: Supports lifecycle management (automated archiving/deletion), object versioning (protection against accidental overwrites), and pre-authenticated requests (sharing data without user credentials).

***

## Steps to configure object storage
- Click on the Burger Menu on the left side, select storage, then go to the object storage & archive storage

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c4f48d9a-af27-42d9-9ad3-ac787bd3a981" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/00eb6cb3-967e-475e-a256-d3ea095c8492" />


***
- Then Click on create Bucket Button
- And give the name to the bucket 
- And Enable auto-tiering seleted i.e on
- Then Click on Create Bucket Button 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7311fe0-1511-4a22-b03b-d2a1c9991847" />

***
- Bastion_Bucket is created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5716dfbb-5dae-4684-8578-b5522b26ff2d" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/252b1adb-e796-4ea1-982f-b28be7c110d5" />

***
# Upload objects in bucket

- Go to objects and click on upload objects
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/37ea0cf2-10e2-46da-9792-b185558fedab" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/696b976a-a324-458d-ad6d-9ddfc106cd0b" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bde36e5e-b156-4785-bb09-9508f780799d" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/29bc41dc-9b21-4aa8-8112-8e51044e8bf4" />


***
- Then Go to Object Tab here you will see the created object
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0aafd94d-1265-404a-9298-e6f5ba6996b5" />

***
#  Create Pre-Authenticated request
- pre-authenticated request (PAR) for a bucket in Oracle Cloud Infrastructure (OCI), you're basically giving someone a special link that lets them interact with that bucket — without needing to log in.

- Now Go to management and click on Create pre-authenticated request
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1f7ef694-6c68-4717-8608-3f9b84ae9536" />

***
- Give the name, select the target as object, paste the name of object as it is uploaded.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/db1ceccd-a2e6-4cc2-98a8-711ae61b593e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f9fdb616-f23f-4479-84f0-1b438527b377" />

***

- click on create pre-authenticated request and copy the URL
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/870af7f8-e64a-42c5-bf33-5d3629da5506" />

***
- Share the URL with the person who requested for it. They will have the access until the set timeline and access level.
- Here 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/88aad373-c93b-4ac0-9ec6-6f38fdb568bb" />

***
# Lifecycle Rule
- Go to Policies, under Lifecycle policy rules, click on create rule 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8f252653-d557-4b4a-b8c5-fb13e59589de" />

***
- Give the name, select target as object, then lifecycle action as 'move to archive' and number of days.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b06cd208-6240-4a97-bdfb-8363682aa396" />

***
- Then create Retention rule 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c55a59b2-3cba-41a7-a578-5adcb7084c8d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b2e1030-0aee-428d-972a-2bc7e9d38745" />

***
- Do not select "Enable retention rule lock"  option then click on create
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/28a4661c-8c2f-4582-adf3-4598b7e3465f" />

***

Optional: Lock the Rule

• After testing, you can click Lock

• After locking:

o Cannot delete objects before expiry

o Cannot modify rule

VERY IMPORTANT

• Once locked, rule cannot be removed or changed



























































