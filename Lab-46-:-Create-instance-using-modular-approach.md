- Earlier in Previous Lab We had created Resource Approach where resources are written directly in the **instance.tf** Terraform files. 

<img width="1307" height="445" alt="resource" src="https://github.com/user-attachments/assets/deca5b4e-1935-4889-96d6-e5f51c9e14f8" />

**In the resource approach, you define every resource directly in your Terraform configuration.**
  
         main.tf
          │
          ├── Provider
          ├── VCN
          ├── Subnet
          ├── Internet Gateway
          ├── Route Table
          ├── Security List
          ├── Compute Instance
          └── Block Volume

***
# Resource Approach is Easy to understand, Good for beginners, Quick to create, Suitable for labs and testing, Fewer files.



# Drawbacks of Resource Approach

* Large files become difficult to manage.
* Code duplication.
* Hard to reuse.
* Less suitable for team collaboration.
* Not ideal for production-scale projects.

So to overcome above drawbacks we are going with a **Modular Approach**


***

# Modular Approach

**A module is a reusable collection of Terraform resources.**

**Instead of putting everything in one file, you divide your infrastructure into logical components,blocks**


**Resource Approach vs Modular Approach**



Feature | Resource Approach | Modular Approach
-- | -- | --
Code Organization | Single file or few files | Separate reusable modules
Reusability | No | Yes
Scalability | Low | High
Maintenance | Difficult as project grows | Easy
Team Collaboration | Limited | Excellent
Code Duplication | High | Low
Suitable for Beginners | Yes | Moderate
Best for Production | No | Yes

***

# Create instance using modular approach

- The Modular Approach is recommended because it improves code reusability, maintainability, scalability, and collaboration. Modules allow you to standardize infrastructure, reduce code duplication, and deploy consistent environments by reusing the same building blocks with different input variables.

# Steps to Create Modular Approach

- Here We are creating Template which is helpful for creating different environment like prod, dev, uat and test 

- Here we segregate the code blocks from main.tf file are keep them in particular folder and wll create particular .tf files 

# Step 1 : Create a folder (terraform_compute_temp) where we store Terraform Configuration files, that files will be used to create compute instance 

<img width="277" height="444" alt="1" src="https://github.com/user-attachments/assets/8cea6a16-2f3e-473f-b0bd-16c64f01dbd7" />

***

# Step 2 : Files to be addded in a terraform_compute_temp are 

### 1 provider.tf

**Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.**

• Tenancy OCID

• User OCID

• Fingerprint

• Private Key Path

• Region

<img width="1311" height="557" alt="4" src="https://github.com/user-attachments/assets/49f94de2-b388-4de7-ae62-4cc31a7a28f4" />


## Separating provider configuration from the rest of the code offers several benefits:

* **Cleaner project structure by separating authentication from infrastructure.**
* **Easier maintenance, since provider settings are in one place.**
* **Reusable modules, because modules don't contain environment-specific credentials.**
* **Simpler environment changes, such as switching regions or credentials.**

***

### 2 main.tf

- In the Terraform modular approach, the main.tf file acts as the entry point (root configuration). Its primary purpose is to call and connect reusable modules instead of directly creating resources. 

- This file does not create resources directly. It calls the modules.

## Responsibilities of Root main.tf

Responsibility | Description
-- | --
Configure Provider | Defines the OCI provider and authentication.
Call Modules | Invokes child modules using module blocks.
Pass Variables | Supplies input values from root variables to modules.
Connect Modules | Uses outputs from one module as inputs to another.
Manage Deployment | Acts as the central orchestration file for the infrastructure.

<img width="1023" height="569" alt="3" src="https://github.com/user-attachments/assets/0661a76d-dde4-4ca3-b511-eaed310962a2" />


## Benefits of Using main.tf in a Modular Approach
* **Keeps the root configuration clean by avoiding large numbers of resource definitions**.
* **Improves reusability, since modules can be used across multiple projects.**
* **Separates responsibilities, making network, compute, storage, and other components easier to manage.**
* **Simplifies maintenance, as changes to one module don't require editing unrelated resources.**
* **Makes collaboration easier, allowing different team members to work on different modules.**

***
 
### 3 priavate_key.pem

**A privatekey.pem file is your SSH private key. It is paired with a public key that is added to the OCI instance during creation.**

**Public key (.pub)** → Uploaded to the instance.

**Private key (.pem)** → Kept on your local machine and used to log in.

<img width="1073" height="576" alt="5" src="https://github.com/user-attachments/assets/d5897ca1-eecb-4be5-aac0-33126b1e4d03" />


***

### 4 variable.tf

**In the Terraform modular approach, the variables.tf file is used to declare input variables. These variables make your Terraform code flexible, reusable, and configurable because values can be passed from the root module to child modules instead of being hardcoded.**

### Why Use variables.tf?

Benefit | Explanation
-- | --
Reusability | The same module can be used in multiple projects.
Flexibility | Values can change without modifying the module code.
Maintainability | Configuration is centralized and easier to update.
Readability | Clearly documents the inputs each module expects.
Environment Support | Different terraform.tfvars files can be used for development, testing, and production.

<img width="959" height="469" alt="6" src="https://github.com/user-attachments/assets/6cf0638a-9e3e-4216-95ed-7b296796f82a" />


***
# Folder and File Structure

<img width="260" height="248" alt="7" src="https://github.com/user-attachments/assets/62c26898-cad1-49c2-8997-bedd75335ca7" />

***
# Now Configure the main.tf file with reference of other files (variable.tf, provider.tf)
 
**• Define the oci_core_instance resource.**

**• Reference the variables declared in variable.tf by using the var.<variable_name> syntax.**

**• This allows the compute instance configuration to dynamically use the input values provided through variables.**

































