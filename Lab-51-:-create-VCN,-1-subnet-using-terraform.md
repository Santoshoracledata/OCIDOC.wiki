# Create VCN Dynamically

## Method 1. Create VCN using Terraform VCN Script 

>Go to Burger Menu 

>Networking Menu 

>Virtual Cloud Networks 

>Then Click On Create VCN Button

<img width="1321" height="295" alt="0" src="https://github.com/user-attachments/assets/38c089a7-0382-4c98-84cc-e937bee05b97" />

***

>Add Virtual Cloud Network Name - Myntra_network

>Select Compartment - Hub_network_compartment

>IPv4 CIDR blocks to 10.0.0.0/24

>And At last Click On Save As Stack Option Instead of Create VCN


### The Save as Stack option in OCI allows you to save your existing cloud resources as Terraform code and create a Resource Manager Stack from them. This makes it easy to manage existing infrastructure using Infrastructure as Code (IaC) without writing Terraform code manually.

### Benefits
* Converts existing OCI resources into Terraform code automatically.
* No need to write Terraform configuration from scratch.
* Enables Infrastructure as Code (IaC) for existing environments.
* Makes resources easier to version-control and automate.
* Simplifies migration from manual resource management to Terraform.

<img width="1341" height="551" alt="1" src="https://github.com/user-attachments/assets/cae23cb8-4dfe-403d-8bad-bf98a84f5377" />

***
Go to Resource Manager -> Stacks

<img width="1355" height="619" alt="2" src="https://github.com/user-attachments/assets/401f982d-5ea1-4b9f-a93e-9457e07d5af7" />

***

### - Here We got the Script Terraform Configuration tab , Download that script which is downloaded in rar file format 

<img width="759" height="38" alt="3" src="https://github.com/user-attachments/assets/3ee58631-34e0-47f6-8f30-c8ab60531b81" />

***

### Now Extract that rar file then we will get the Terraform script which contains below code 

               provider "oci" {}

               resource "oci_core_vcn" "generated_oci_core_vcn" {
	                                     cidr_blocks = ["10.0.0.0/24"]
	                                     compartment_id = "ocid1.compartment.oc1..aaaaaaaa33umumznfp6i5yyb4pkuidj3ibh2rxnn47sccnkjdt6tmfnx74aq"
	                                     display_name = "Myntra_network"
	                                     dns_label = "Myntranetwork"
	                                     is_ipv6enabled = "false"
                                             }

***

## provider "oci" {} Block 

The OCI Provider is a Terraform plugin that enables Terraform to communicate with Oracle Cloud Infrastructure (OCI). It authenticates to your OCI account and allows Terraform to create, update, and delete OCI resources such as VCNs, subnets, compute instances, block volumes, load balancers, and databases.

### Explanation of Each Parameter

Parameter | Description
-- | --
provider "oci" | Specifies that Terraform will use the Oracle Cloud Infrastructure provider.
tenancy_ocid | The OCID of your OCI tenancy.
user_ocid | The OCID of the OCI user used for authentication.
fingerprint | The fingerprint of the uploaded API signing key.
private_key_path | Path to the private API key (.pem) file on your local machine.
region | The OCI region where resources will be created (e.g., ap-mumbai-1).

***

## How the OCI Provider Works
 
                Terraform Configuration
                            │
                            ▼
                       OCI Provider
                            │
                  Authenticates using API Key
                            │
                            ▼
                      OCI REST APIs
                            │
                            ▼
              Creates/Updates/Deletes OCI Resources


## Why Do We Need the OCI Provider?

* Connects Terraform to OCI.
* Authenticates using OCI credentials.
* Calls OCI APIs to manage resources.
* Enables Infrastructure as Code (IaC).
* Supports automation and repeatable deployments.


## The OCI Provider is a Terraform plugin that authenticates with Oracle Cloud Infrastructure and enables Terraform to provision and manage OCI resources using Infrastructure as Code (IaC).

***

## Now Go To Developers Tool and Select Code Editor

<img width="1349" height="139" alt="4" src="https://github.com/user-attachments/assets/3d2b805f-a4b8-4f4f-a768-6d380bd06381" />

***

## Now Create Folder To use the downloaded script to create VCN 

- Folder VCN is created

<img width="251" height="252" alt="5" src="https://github.com/user-attachments/assets/b28da0d6-90ef-4c94-bc0e-6df4ffdbe54f" />


***

## Create Main.tf file and privatekey.pem file

<img width="251" height="351" alt="6" src="https://github.com/user-attachments/assets/4ef7b319-964e-4d19-ba62-079957097135" />



>main.tf 

             provider "oci" {

            auth             = "APIKey"
           tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
           user_ocid        = "ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la"
           fingerprint      = "8f:d8:5c:f7:0d:f8:aa:f9:82:8b:d6:27:82:79:ac:4d"
           private_key_path = "~/vcn/privatekey.pem"
           region           = "eu-frankfurt-1"

       }

      resource "oci_core_vcn" "generated_oci_core_vcn" {
 	          cidr_blocks = ["10.0.0.0/24"]
	         compartment_id = "ocid1.compartment.oc1..aaaaaaaa33umumznfp6i5yyb4pkuidj3ibh2rxnn47sccnkjdt6tmfnx74aq"
	         display_name = "Myntra_network"
	         dns_label = "Myntranetwork"
	         is_ipv6enabled = "false"
         }

***

# Till Now We Created the VCN name Myntra_network Now we have to create a 1 Subnet within that Myntra_network 























