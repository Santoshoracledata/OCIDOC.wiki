# Tags in Oracle Cloud Infrastructure (OCI)

- Tags in OCI are labels or metadata attached to cloud resources to help organize, track, control, automate, and manage resources.

- Tags help you identify resources easily, especially when you have many instances, databases, networks, storage volumes, and other OCI services.

- Tags are defined under namespace, A tag namespace is a secure, user-defined container that groups related tag keys

- Tags are metadata key-value pairs assigned to resources 

## Example

Environment.Project=Alpha

**where "Environment" is the namespace,"Project" is the tag key, and "Alpha" is the value.**

***

## You can attach tags to resources like:

* Compute Instances
* Block Volumes
* VCNs
* Load Balancers
* Databases
* Buckets
* Subnets
* Kubernetes Clusters
* Almost every OCI resource

***

## Why Tags are Important in OCI

**Tags help organizations:**

Purpose | Example
-- | --
Resource organization | Identify resources by department
Cost tracking | Track billing for projects
Automation | Automatically stop dev instances
Security & governance | Apply policies using tags
Searching resources | Find resources quickly
Lifecycle management | Identify old resources
Reporting | Generate project-wise reports

***
## Real-Life Example

### Suppose a company has 500 cloud resources.

**Then Without tags:**

- Difficult to identify resources
- Hard to know owner
- Billing confusion
- Unused resources remain running

With tags:

Resource | Tags
-- | --
VM-1 | Env=Prod, Dept=Finance
VM-2 | Env=Dev, Owner=Rahul
DB-1 | Project=ERP

**Now administrators can:**

* Filter resources
* Generate billing reports
* Apply policies
* Automate operations

***
## Types of Tags in OCI

### OCI mainly supports:

* Free-form Tags
* Defined Tags
* Default Tags
* System Tags

## 1. Free-form Tags

* Free-form tags are simple key-value pairs.
* No namespace required.

**Features**
- Easy to create
- Flexible
- No predefined structure
- Good for small environments

**Example**

Project : Training

Team : Cloud

--------------------------

Owner : Santosh

Environment : Dev

***

## 2. Defined Tags

Defined tags are more structured and controlled.

**They require:**

* Namespace
* Tag key
* Optional predefined values

Example:

Namespace : Operations

Tag Key : Environment

Value : Production


### Full Tag 

 Operations.Environment = Production

### Components of Defined Tags

Component | Meaning
-- | --
Namespace | Group of tags
Tag Key | Actual tag name
Value | Assigned value

***

### Example

 Namespace: 

          Finance

Tag Keys:

        CostCenter
        Project
        Owner

Applied tag:

Finance.Project = ERP

# Advantages of Defined Tags

**Standardization** - Everyone uses same format.

**Governance** - Admins control allowed tags.

**IAM Integration** - Policies can use defined tags.

**Automation**- Useful for scripting and resource management.

**Cost Tracking** - OCI Cost Analysis works better.

**Defined Tag Example in Company**

Namespace | Key | Value
-- | -- | --
HR | Environment | Prod
HR | CostCenter | CC100
IT | Backup | Enabled

***
## 3. Default Tags

Default tags are automatically added to new resources at the time of resource creation

**Useful for:**

* Tracking creators
* Compartment identification
* Automation

**OCI Automatically Creates Some Default Tags**

**Example:**

Oracle-Tags.CreatedBy

Oracle-Tags.CreatedOn

**These help identify:**

Who created resource

When resource was created

**Example**

Oracle-Tags.CreatedBy = santosh@example.com

Oracle-Tags.CreatedOn = 2026-05-28

***
## 4. System Tags

* System-generated tags managed by OCI.
* Users usually cannot modify them.
* Used internally by OCI services.

***

## Tag Namespace in OCI

**A namespace is a container for defined tags.**

Example:

 Namespace = Finance

Inside it:

* Project
* Environment
* CostCenter

***


**Structure of Defined Tags**

Namespace.Key = Value

**Example:**

Operations.Environment = Production

***

## Tagging Workflow in OCI

## Step 1: Create Namespace

Example:

Operations

## Step 2: Create Tag Keys

Example:

Environment

Department

Owner

## Step 3: Apply Tags

Example:

Operations.Environment = Dev

***

## Example Complete Setup

**Namespace  : Company**

Key | Allowed Values
-- | --
Environment | Dev/Test/Prod
Department | HR/IT/Finance
Backup | Yes/No

***

## Common OCI Tag Examples

Purpose | Example
-- | --
Environment | Dev
Owner | Santosh
Department | Finance
Application | ERP
CostCenter | CC101
Backup | Enabled
Criticality | High

***

## Simple Visual Representation 
<img width="224" height="192" alt="tag" src="https://github.com/user-attachments/assets/b9450aa0-ca44-4742-9dae-c5ad768c9bbe" />

***

## OCI Tag Flow

<img width="356" height="320" alt="tag1" src="https://github.com/user-attachments/assets/845e2acd-2cb2-4286-8b81-592f17803232" />

***

## Free-form vs Defined Tags

Feature | Free-form | Defined
-- | -- | --
Structure | Flexible | Controlled
Namespace | No | Yes
Governance | Weak | Strong
IAM Support | Limited | Better
Enterprise Use | Small setups | Recommended

***

## OCI Tags are extremely important for:

* Resource organization
* Governance
* Automation
* Billing
* Security
* Searching
* Compliance

***

# Steps to Create Tag

## First Create Namespace

### Step 1:

**Burger Menu → Governance & Administration → Tenancy Management → Tag Namespaces**

<img width="1315" height="501" alt="tag11" src="https://github.com/user-attachments/assets/37b6b078-dd1a-4a36-aebe-420e0f5eba0d" />

***

### Step 2:

**We can create tag at root level or any specific compartment level , here we are creating at compartment level**

**Click on Create Namespace**

<img width="1300" height="427" alt="namespace1" src="https://github.com/user-attachments/assets/2f5b8cb6-a682-4b6b-863a-be98dfedf0a0" />

***

### Step 3:

Select compartment - st_practice2
 
Namespace name - St_practice2_flipkat_tag

Description - This tag is for flipkart application 

Then Click create

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0ca9c85b-6672-4cdb-bdcb-9a5afa6fbdf1" />

***

# Create Tag Key Definition

## Step 1: 

**Open Namespace**

<img width="1337" height="452" alt="namespace2" src="https://github.com/user-attachments/assets/59fb54cc-6782-47bf-8b5c-58a034bd1596" />

***

## Step 2:

**Click Create Tag Key Definition**

<img width="1325" height="450" alt="namespace3" src="https://github.com/user-attachments/assets/0c591015-46ab-421b-8045-4f8304e8d79e" />

***

## Step 3:

Enter Tag Key Details

Name:

Description:

- Always on the cost tracking This Cost-tracking tags are passed to the billing system to allow you to filter your bill and view usage by tag.

• **Static Value**: A tag value type where the user manually types in a custom string to set the value for the tag key.

• **A List of Values**: A tag value type where the user must select from a predefined drop-down list of specific options (such as prod, uat, test, or dev) to set the value for the tag key.

- Then Click Create 

<img width="1331" height="543" alt="namespace4" src="https://github.com/user-attachments/assets/1af67478-2706-4238-acea-591a2bfe2358" />


<img width="1335" height="531" alt="namespace5" src="https://github.com/user-attachments/assets/6a9c931d-1fd0-42d3-ba55-b235a0bc6900" />


***

# Now Apply Defined Tags to Resource

### Step1:

Open Resource

Compute → Instances

Open instance.

Click Tags

<img width="1318" height="499" alt="tag111" src="https://github.com/user-attachments/assets/9db59b02-a075-4462-87fa-338fa161bb51" />

***

### Step 2

**Go to Tag Tab and click on add tag button**
<img width="1318" height="465" alt="tag1111" src="https://github.com/user-attachments/assets/8ac2fad0-034e-4c86-a779-725497d8bb6a" />


***

<img width="1332" height="595" alt="image" src="https://github.com/user-attachments/assets/fe54d971-f133-4a1e-9a2a-dab4df11cc74" />

***

<img width="1327" height="582" alt="image" src="https://github.com/user-attachments/assets/d0df0d8d-e374-4055-a961-493a7a3732af" />













































































