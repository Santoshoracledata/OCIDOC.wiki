# Terraform 

**Terraform, developed by HashiCorp, is a leading IaC (Infrastructure as code) tool that allows organizations to define their infrastructure in a declarative manner, ensuring consistency and automation. With Terraform, IT teams can efficiently manage cloud and on-premises environments, eliminating the need for manual interventions.**

***
# Infrastructure as a code

**Infrastructure as code (IaC) is the ability to provision and support your computing infrastructure using code instead of manual processes and settings. Any application environment requires many infrastructure components like operating systems, database connections, and storage.**

***

# The major difference between creating an OCI Compute Instance using the OCI Console and creating it using a script (Terraform, OCI, CLI) is manual provisioning vs. automated, repeatable provisioning.


Feature | OCI Console | Scripting (Terraform/CLI/OCI)
-- | -- | --
Method | Manual through web interface | Automated using code
Ease of Use | Beginner-friendly | Requires scripting knowledge
Speed | Slower for multiple instances | Very fast, especially for many instances
Repeatability | Manual repetition | Same script creates identical resources every time
Automation | Limited | Fully automatable
Scalability | Not suitable for large deployments | Excellent for large-scale deployments
Version Control | No | Yes (Git can track changes)
Error Reduction | Higher chance of human error | Less human error once the script is tested
Infrastructure as Code (IaC) | Not supported | Supported (Terraform)
Best Use Case | Learning, testing, one-time deployments | Production, DevOps, CI/CD pipelines

***

# - The Way we Create Instance in Console the Same way we are going to create a Instance script , but instead of Creating the instance we go for **Save as Stack** option

<img width="1357" height="637" alt="0" src="https://github.com/user-attachments/assets/25720bef-700a-4f3e-851b-52d157c035db" />

***

# - Stack is Created Terraform_Server 

<img width="1345" height="621" alt="1" src="https://github.com/user-attachments/assets/700d4726-8d5f-4f3d-8631-ef7ff4a90caf" />

***

# Keep This as it is and click next

<img width="1359" height="583" alt="2" src="https://github.com/user-attachments/assets/b1a2972b-c06c-4863-bc5c-16ce5b0d8f84" />


***

# Here WE need Only Script To create Instance so WE just download the created script 

<img width="1366" height="768" alt="3" src="https://github.com/user-attachments/assets/b524f20e-1adb-4d59-8a2f-dac83841e671" />

***

# Terraform_server stack is created 

<img width="1361" height="635" alt="4" src="https://github.com/user-attachments/assets/97520daa-894f-4cf5-aade-d059cde29ff8" />

***

# - Download Terraform Configuration, The Downloaded file is in the RAR format 

<img width="145" height="187" alt="5" src="https://github.com/user-attachments/assets/5837dd0f-889a-458c-a5b0-f5d99259a285" />

***
# - main.tf file is created and .tf is an extention stands for terraform file 

<img width="1213" height="527" alt="6" src="https://github.com/user-attachments/assets/7d3f4d84-c85e-438d-98ab-c29e6d28692d" />

***

# - Now Go to Inbuild Code Editor in the OCI and create Instance.tf file and paste the content from main.tf (Instance Script)

<img width="1355" height="193" alt="7" src="https://github.com/user-attachments/assets/4ae7e5c4-8d01-4aeb-b153-599b384f1235" />

***

<img width="1298" height="426" alt="8" src="https://github.com/user-attachments/assets/d99567cf-7e5e-4be2-b77d-f555afe424b7" />

***

<img width="424" height="291" alt="9" src="https://github.com/user-attachments/assets/ca250eac-9a0c-40ab-a42e-b7456ab3ff4f" />

***

# - Now We have to Generate Public key and Private key, And download these keys, for instance creation we require a public key, so here we upload a public key and see configuration file preview

<img width="1335" height="595" alt="10" src="https://github.com/user-attachments/assets/efe29eab-7f60-46b6-b1c0-3649ddf2b44b" />

***

<img width="1349" height="647" alt="11" src="https://github.com/user-attachments/assets/9059c5bf-6ca8-4112-9c7d-a4cae89765bb" />

***

<img width="1349" height="627" alt="14" src="https://github.com/user-attachments/assets/34d8bc68-f4aa-4940-9438-c35068eb0123" />

***

<img width="1355" height="561" alt="12" src="https://github.com/user-attachments/assets/48591c52-faee-4011-b477-a21f98bceee2" />

***

# - Now Create primarykey.pem file that file is require while creating the instance 
 (check the file path using PWD command at terminal)
- Copy the Private key downloaded form API keys

<img width="1353" height="589" alt="13" src="https://github.com/user-attachments/assets/ac5925ad-0fd6-4835-a500-91bf3f865d4d" />

***
# Configure the OCI Provider Block (Manually We have to add below parameter to instance file )

• auth

• tenancy_ocid

• user_ocid

• fingerprint

• private_key_path

• region

**Example:**

        provider "oci" {
              auth             = "APIKey"
              tenancy_ocid     = "ocid1.tenancy.oc1...."
              user_ocid        = "ocid1.user.oc1...."
              fingerprint      = "xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx"
              private_key_path = "~/.oci/oci_api_key.pem"
              region           = "us-phoenix-1"
        }

<img width="855" height="161" alt="a" src="https://github.com/user-attachments/assets/f772039c-8bb2-4b48-8455-553044f40e52" />

***

# Now go to  the Terminal is run below command 

     cd <terraform-folder-path>

***

# Now run the terraform with below command at terminal

            terraform init

<img width="1347" height="447" alt="17" src="https://github.com/user-attachments/assets/4ffd6320-4d40-421d-ba21-232c27d190bd" />

***

<img width="1353" height="621" alt="16" src="https://github.com/user-attachments/assets/9b38ac34-235c-4dfc-9265-40ea54c92407" />


***
# Run the following command to review the execution plan and verify the resources Terraform will create:

     terraform plan

***
# Apply the Terraform Configuration

**Run the following command to create the resources in OCI:**

          terraform apply

<img width="1073" height="151" alt="19" src="https://github.com/user-attachments/assets/eaa64bda-107e-4146-8740-5bef1371a731" />

***
 
# Terraform_server is successfully created

<img width="1137" height="145" alt="18" src="https://github.com/user-attachments/assets/4f28b345-4ea0-4076-a6bb-8b585831b58c" />

***

# Terraform_server is running succssfully

<img width="1357" height="605" alt="20" src="https://github.com/user-attachments/assets/14ccae18-4e4f-4252-a99c-8382d338170b" />

***

# Now we can destroy the server as well using below command 

        terraform destroy

<img width="991" height="141" alt="21" src="https://github.com/user-attachments/assets/6f777aff-8349-4c2e-9c63-58539efb33fe" />

***

<img width="1205" height="141" alt="22" src="https://github.com/user-attachments/assets/c131abfb-ae50-4dda-b120-f21821a40962" />

***

<img width="1347" height="567" alt="00" src="https://github.com/user-attachments/assets/b1c8e9d8-c50c-481e-9d1b-586107d3d0ef" />

***








