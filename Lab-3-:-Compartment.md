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

