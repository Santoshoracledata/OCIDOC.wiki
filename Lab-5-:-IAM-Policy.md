# IAM Policy

- Oracle Cloud Infrastructure (OCI) Identity and Access Management (IAM) policies are human-readable statements that grant specific groups permission to manage or use resources within a compartment or the entire tenancy

- In Oracle Cloud Infrastructure (OCI), an IAM policy is a set of rules that defines who can access what resources, and how.

- Policies follow the syntax: Allow group <group_name> to <verb> <resource-type> in <location>. They are essential for enforcing zero-trust security by defining granular access control, such as allowing developers to manage instances only in a specific, non-production compartment.

## Key Aspects Of IAM Policy

### Policy Structure: Policies consist of one or more statements. Key components include:
* Group: The group of users receiving permissions.
* Verb: Level of access (inspect, read, use, manage).
* Resource-Type: The specific OCI resource (e.g., instances, virtual-network-family, buckets).
* Location: The compartment name or "tenancy".

### Verb Definitions (4 levels)
* inspect: Lists resources. (1stLevel - They can only see the service , mainly use full in case of Cloud Audit )
* read: Includes inspect + gets metadata.(2nd Level)
* use: Includes read + updates/patches resources.(3rd Level)
* manage: Includes all permissions.(4th Level)

### Levels of Definition:
 Policies can be defined at the tenancy level (global) or at the compartment level (specific to a project or unit).

### Best Practices:
 Adhere to the principle of least privilege, use compartments to organize resources, and use meaningful names to avoid confusion.

***
## Examples of Policies
### Allow Object Storage Access: 
- Allow group ObjectAdmins to manage objects in compartment Projects.

### Allow Network Access: 
- Allow group NetworkAdmins to manage virtual-network-family in tenancy.

### Limit Instance Access: 
- Allow group Developers to use instances in compartment Development

***

# Steps To Create IAM Policy

- First click on the Burger Menu then click on select Identity & Security then Policies 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/31cfac96-a848-433e-af00-349f41ea6cfa" />

***
- Then Click on Create Policy named flipkart_network_policy 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/25550639-ff27-4e1f-ad16-fd6d48910854" />

***
- Then Click on Policy Builder where we can write a policy 
Allow group Santosh_flipkart_group to manage all-resources in compartment flipkart_network_compartment
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/190f8866-4319-4817-a726-2054e45f2d40" />

***
- Policy flipkart_network_policy is created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/67ae404a-3e8d-49c8-91dc-35b16ab9eb52" />







