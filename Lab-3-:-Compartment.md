# Compartment 
- A compartment in Oracle Cloud Infrastructure (OCI) is a fundamental logical container for organizing and isolating resources like Compute, Storage and Networking. Every OCI resource must belong to a compartment , acting as mandatory security and governance boundary. They enable tailored access control policies and cost tracking across a hierarchy up to Seven level Deep 

# Key Aspects of OCI Compartments

**Logical Organization: Used to structure resources by project, department, or environment (e.g., Development, Production)**

**Access Control (IAM): Policies are written to grant specific user groups access to specific compartments, restricting access to sensitive resources.**

**Resource Management: Every resource (VM, VCN, Volume) is created in a specific compartment, allowing for easy management of related services.**

**Hierarchical Structure: You can create child compartments within the root compartment, allowing for nested structures (up to 7 levels deep).**

**Root Compartment: Upon tenancy creation, you receive a root compartment, which holds all resources.**

### -- In General 
- Compartment is like an application name or project name where we are trying to create cloud services for any Company 
- Tenancy Name is always a root compartment 
- After That Application Compartment is there 
- After that Service Compartment is there, here we can create different services as per requirements 
- So standard structure is as , Root -> Application (child) -> Services 

### -- Simplified Example
- Tenancy = Apartment
- Compartments = Rooms inside Your Apartments
- Resource = Furniture / items in each room
- Policies = Who is allowed to enter in each room  

### --Detail Real World Example 

 **You run a company called Accenture and use OCI**

Step 1 : For Accenture Company You might create Below Compartments:
* Dev (for developers)
* Test (for QA team)
* Prod (for live production apps)
* HR (for internal HR systems)

Step 2: Add resources
* In Dev: test servers, experimental apps
* In Test: staging environments
* In Prod: live website, customer database
* In HR: employee data systems

Step 3: Apply access control (IAM policies)
* Developers → access only Dev
* QA team → access Test
* Admins → access all compartments
* HR team → access only HR

# Steps To Create Compartments in OCI

**- Login to OCI Account and add your login details after sign in authentication is required which is send on your phone approve it and login**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c2cf6b9d-36bb-47b8-8054-d21bd533b559" />

**- After login to OCI Acoount at right most corner you will get your details like regin where you created the account , username , tenancy name**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/29aa398d-f5f6-4916-bb14-4ba1008f69c8" />


**- Then click on upper left corner where burger menu is there click on it to see menus **

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d391922c-3460-4bad-a51e-1868fb9bf1f1" />

**- Click on Identity and Security and then Compartment **

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0b1bde41-8909-4582-ac25-1f4e45825a2b" />

**- Here cloudskill(root) St_practice2 is an Application Compartment for practice purpose created , Normally it is an application name so this compartment is know as application level compartment child compartment , below that we can create compartment which is service compartment where we can provide services like compute,network and storage )**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b605a6d7-bab1-4e28-b74d-187935deaa5e" />

**- Below 3 compartments are created in St_practice2 compartment Production_Compartment , Test_Compartment , Developmemt_Compartment**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f00604bd-b999-4533-8797-9610b0e977c7" />



 


