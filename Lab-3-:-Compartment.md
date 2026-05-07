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

***

# Steps To Create Compartments in OCI

- Go to Burger Menu Select Identity & Security Option then Identity -> Compartment , click on compartment.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1eedf121-0097-4626-a552-bb52221e878a" />

***
- Click on St_practice2 compartment which is already created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/050d8595-e22e-4d08-83e1-70b65448567c" />
***
- Here Application Compartment is St_practice compartment which is child compartment of cloudskill compartment (root , parent compartment) 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9971c427-ca3e-420b-b5d3-461cd033d324" />

***
-  Now  Here We got a Project of Company Myntra , They want to move there data to cloud so here we will create a Application compartment names Myntra
 under St_practice2 compartment 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eff93d4f-259d-4883-b429-7832239f88aa" />

***
- Now Myntra Application Compartment is created under which we create sub compartment for network service and compute and storage related services 
 Now child compartment Myntra_Network_compartment is Created for network related Service
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b30c6990-aaea-4e24-b187-95a1aba08a4a" />

***
- Again Myntra_Compute_and_storage_compartment is created for compute and storage related services
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fa7a3ba0-a400-4302-a3ef-dc0bd0490c96" />
***
- Here One Application Compartment is created and under that 2 sub compartments are created for network and compute related Service 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/776a7f07-2650-4edc-9864-fff304a1dd62" />





















































***
