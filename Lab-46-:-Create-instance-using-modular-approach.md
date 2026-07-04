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

<img width="1069" height="417" alt="8" src="https://github.com/user-attachments/assets/a7b119fe-815e-4ca8-985c-8778c4e96a07" />

***

<img width="1073" height="441" alt="9" src="https://github.com/user-attachments/assets/bd30e2d7-55ba-4728-8cae-b2496388ff12" />

***

<img width="765" height="385" alt="10" src="https://github.com/user-attachments/assets/821913aa-cc79-473f-a7b2-084eb60f98ed" />

***

# In Terraform, an environment is a separate deployment of the same infrastructure for a different purpose. Each environment has its own configuration, state, and resources, even though it can use the same Terraform modules.

**Common environments include**

Environment | Purpose
-- | --
Development (Dev) | Used by developers to build and test new features.
Testing (Test) | Used by QA teams to verify functionality before release.
Staging (Stage/UAT) | A production-like environment used for final validation.
Production (Prod) | The live environment used by end users.

- Now we are going to create a dev Environment , which require dev folder and withing this a instance.tf file, provider.tf file and 

<img width="216" height="186" alt="11" src="https://github.com/user-attachments/assets/4dd5dfbd-bd3d-4f78-bf5d-2d17b6c7e0df" />

***

## Create the provider.tf file inside the dev folder. 
• Tenancy OCID

• User OCID

• Fingerprint

• Private Key Path

• Region

<img width="1095" height="306" alt="12" src="https://github.com/user-attachments/assets/2b48ae61-bdad-41aa-b5bb-88ba971634b3" />


***


## Create the instance.tf File

**Create the `instance.tf` file inside the dev folder.**

**Use the module block to reference the reusable Terraform module located in the root_application folder and provide the required input values for the Development environment.**

**The module configuration includes below parameters and its values**

• Module name = dev_instanc

• Module source path = /home/santoshtan/root_application

• Display name = Terraform_server

• Memory = 12

• CPU count = 1

<img width="609" height="253" alt="13" src="https://github.com/user-attachments/assets/b67300ae-b5c7-4d7a-a7df-9e8daa2a7076" /> 


***

# Now we can create an dev instance 

- Go to dev folder and right click on the instance.tf file and click on a open terminal option.


<img width="542" height="423" alt="14" src="https://github.com/user-attachments/assets/698d79f4-bd2b-4802-ab8c-96a44a93da9a" />


***


## Now run the terraform command 

    terraform init 

<img width="677" height="271" alt="16" src="https://github.com/user-attachments/assets/654f6ebd-85a2-423f-9407-ac423ca12d2b" />

***

## Review the execution plan 

    terraform plan

<img width="1069" height="279" alt="17" src="https://github.com/user-attachments/assets/c43809e6-2bd3-411b-95b1-7d46a4d77a1e" />


***

## terraform apply is the Terraform command that creates, updates, or deletes infrastructure to match the configuration files (.tf files).


        terraform apply


<img width="859" height="271" alt="18" src="https://github.com/user-attachments/assets/26148a71-5f16-4637-ac9e-56fbf4613aa9" />

***

Through Terrform we creted dev instance named 
<img width="973" height="273" alt="19" src="https://github.com/user-attachments/assets/6b326b09-e477-4bf6-ab3f-5ef241a6f326" />


***

## `Terrform_server` instance is created 

<img width="1355" height="591" alt="20" src="https://github.com/user-attachments/assets/3dc5798d-bd3d-4ca7-b998-371f6e0a8bca" />

***

## Now View the Terraform State
- Below  command gives the terraform state

        
         terraform state list


<img width="703" height="93" alt="21" src="https://github.com/user-attachments/assets/9f0f1ca2-7d66-4076-84f6-4a40346799c1" />

***

## Now Destroy the Compute Instance

**To destroy only the Compute Instance without affecting other Terraform-managed resources, run the following command:**

                     
                     terraform destroy

                   
          
<img width="1088" height="351" alt="23" src="https://github.com/user-attachments/assets/1714a430-3419-438a-a697-86aa602ea949" />
          
***

# The Terraform Modular Approach is a way of organizing Terraform code into small, reusable, and independent modules instead of writing all resources in one large main.tf file.

# We are creating and arranging the files in below folder and file format 


<img width="209" height="332" alt="24" src="https://github.com/user-attachments/assets/976adcc1-7fac-48e2-9bb2-cffb084e84a1" />


***
# Environments in OCI Terraform

**An environment in OCI Terraform is a separate deployment of the same Terraform code for a specific purpose, such as:**

* Development (Dev)
* Testing (Test)
* User Acceptance Testing (UAT)
* Production (Prod)

**So as per industry requirement we are following the above environments to run an application so we are now creating a different environment folders and specific instances also**

<img width="1332" height="554" alt="25" src="https://github.com/user-attachments/assets/dcfb1ffa-7457-4b94-8f43-960fe470f1be" />


***

# Now all created servers are destroyed 

<img width="1289" height="509" alt="26" src="https://github.com/user-attachments/assets/8b140be8-2939-48fd-aff8-79227dcdcbc5" />




