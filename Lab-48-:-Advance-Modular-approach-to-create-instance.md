# Advance Modular approach to create instance

# STEP 1

## First We Create Template with folder name root_application

<img width="241" height="113" alt="1" src="https://github.com/user-attachments/assets/d3898161-649c-48ab-bbbf-6d6b9b1d6e80" />

***
## Where We have files 


**main.tf**

**privatekey.pem**

**provider.tf**

**variable.tf**

# (At last we will remove provider.tf file from root_application folder because after adding terraform.tfvars file in dev folder we got the error saying multiple provider.tf files are present and because of this terraform apply command will not work  )

***

## main.tf file code

       resource "oci_core_instance" "generated_oci_core_instance" {
	agent_config {
		is_management_disabled = "false"
		is_monitoring_disabled = "false"
		plugins_config {
			desired_state = "DISABLED"
			name = "WebLogic Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Vulnerability Scanning"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Oracle Java Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "OS Management Hub Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Management Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Fleet Application Management Service"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Custom Logs Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute RDMA GPU Monitoring"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Run Command"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Auto-Configuration"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Authentication"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Cloud Guard Workload Protection"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Block Volume Management"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Bastion"
		}
	}
	availability_config {
		recovery_action = "RESTORE_INSTANCE"
	}
	availability_domain = "Xmsk:EU-FRANKFURT-1-AD-1"
	compartment_id = "ocid1.compartment.oc1..aaaaaaaa7aasgy6t66mg3cxu4yvh6iuwrcrur4ws5iyidgyb6ysim4brkqua"
	create_vnic_details {
		assign_ipv6ip = "false"
		assign_private_dns_record = "true"
		assign_public_ip = "true"
		subnet_id = "ocid1.subnet.oc1.eu-frankfurt-1.aaaaaaaal6t3bvtun4mgd3zezl24cwhjha7eq4s5247xwx43zqpklzx3gd7q"
	}

	display_name =var.dev_display_name
	instance_options {
		are_legacy_imds_endpoints_disabled = "true"
	}
    
	is_pv_encryption_in_transit_enabled = "true"
	metadata = {
		"ssh_authorized_keys" = "ssh-rsa     AAAAB3NzaC1yc2EAAAADAQABAAABAQCqaf5QtbMUNhOikhbVnY6Z23bKLjgIUr1ttHQVL2MAbi//eOlP+TaVHVz36r0QUF6dUKApGc90NUdEkKM+G9X6Hrw3Vuz56VmFa03hMMDPB4S1SD49iosLH5EykGxX6v+k1rGo3CKESx/TzyjP4BQeDJ2F+V2F06MHC5MvBB6cTSXsxvGEhc5Fn/nzxBsVuCu95ce1OoPqE0tZ1tdOF+fU2BpaZKST7JrS/sVZK9ilyiVtI5LSq7N/naDhQCRuQTXr0wVvbIZoKWvZQMjFt2nwxVKoESThycESDW4xpWbCoyMjwln0EW334+ey4xKj8NolpWXqOCTDDWXP6NmzsGAL ssh-key-2026-05-03"
	}
	platform_config {
		is_symmetric_multi_threading_enabled = "true"
		type = "AMD_VM"
	}
	shape = "VM.Standard.E5.Flex"
	shape_config {
		memory_in_gbs = var.dev_memory_in_gbs
		ocpus =var.dev_cpu_in_count
	}
	source_details {
		boot_volume_size_in_gbs = "50"
		boot_volume_vpus_per_gb = "10"
		source_id = "ocid1.image.oc1.eu-frankfurt-1.aaaaaaaaoiwaatpf6sjtuhyoupgloykq72wydgv2u36q6wqqjxke5vkwmyzq"
		source_type = "image"
	}
    }

## private.pem file 

<img width="867" height="445" alt="3" src="https://github.com/user-attachments/assets/7c95a8a8-75f1-42b7-967d-4d1d02ab0c82" />


### provider.tf


          provider "oci" {

           auth             = "APIKey"
           tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
           user_ocid        = "ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la"
           fingerprint      = "8f:d8:5c:f7:0d:f8:aa:f9:82:8b:d6:27:82:79:ac:4d"
           private_key_path = "/home/santoshtan/root_application/privatekey.pem"
           region           = "eu-frankfurt-1"

         }

## variable.tf file

**Here 3 variables are declared with type string**

**1. dev_display_name**

**2. dev_memory_in_gbs**

**3. dev_cpu_in_count**


          variable "dev_display_name"{

                              type = string
                              description = "this variable defines display name"
                                }

            variable "dev_memory_in_gbs"{
                             type = string
                             description = "this variable defines memory size"
                              }

                 variable "dev_cpu_in_count"{
                            type = string
                          description = "this variable defines ocpu count"
              }

***

# STEP 2

# Now to Create Dev Environment we create another folder named dev

<img width="206" height="297" alt="4" src="https://github.com/user-attachments/assets/5f225eaf-6c05-4523-99e3-5cfefc9994e8" />

# After that we add two  files 

## instance.tf file 


                module "dev_instanc"{
                       source = "/home/santoshtan/root_application"
                       dev_display_name = "Production_server"
                       dev_memory_in_gbs = "12"
                       dev_cpu_in_count = "2"
               } 

                // if we want multiple instance then we add another module in instance.tf file 

                 module "dev_instanc1"{
                       source = "/home/santoshtan/root_application"
                       dev_display_name = "Dev_server"
                       dev_memory_in_gbs = "12"
                       dev_cpu_in_count = "2"
               } 


## provider.tf file

                  provider "oci" {

                                    auth             = "APIKey"
                                    tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
                                     user_ocid        = "ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la"
                                    fingerprint      = "8f:d8:5c:f7:0d:f8:aa:f9:82:8b:d6:27:82:79:ac:4d"
                                     private_key_path = "/home/santoshtan/root_application/privatekey.pem"
                                    region           = "eu-frankfurt-1"

                      } 

# Then At last We Open Dev Terminal and run below commands

                terraform init
                terraform plan
                terraform apply

Then Instance Dev_server is Created , Now we can destroy that server using below command 

             terraform destroy

***

# Earlier, while creating different environments, we used the modular approach. However, according to coding standards, when we need multiple instances in each environment (for example, three instances in the Dev environment), we had to create multiple module blocks to provision those instances.

# To make the code more scalable and maintainable, we are now adopting a dynamic approach using Terraform loops (for_each or count) along with the terraform.tfvars file. This allows us to define the required number of instances and their configurations in the terraform.tfvars file, and Terraform automatically creates them without the need to write multiple module blocks. Let's explore this new approach.


# Now again dev folder is created

<img width="253" height="257" alt="5" src="https://github.com/user-attachments/assets/135d949b-97f9-4558-a544-84e2ae49a1ac" />

Here we add 2 files 

## instance.tf


Earlier are passing multiple modules if we need multiple instances but as per programming this way of creating instance is rewritting the modules again and that will not be followed by organizations so here we use for each loop 


The for_each meta-argument in Terraform allows you to create multiple resources from a map or set of strings. It is commonly used in OCI Terraform to create multiple compartments, VCNs, subnets, instances, buckets, and more without repeating code.

                   resource "resource_type" "resource_name" {
                                    for_each = <map_or_set>

                                       # Use each.key and each.value
                             }

* each.key – The key from the map (or the value if using a set).

* each.value – The value associated with the key.

                   // dynamic way 
 
                   module "dev_instanc"{
                              source = "/home/santoshtan/root_application"

                               for_each = var.inst_var                           
                               dev_display_name = each.value.dev_display_name
                               dev_memory_in_gbs = each.value.dev_memory_in_gbs
                              dev_cpu_in_count = each.value.dev_ocpus

                            } 

              
                  // Earlier way of creating instance without for each loop

                      module "dev_instanc"{
                       source = "/home/santoshtan/root_application"
                       dev_display_name = "Production_server"
                       dev_memory_in_gbs = "12"
                       dev_cpu_in_count = "2"
               } 


***


## provider.tf

                  provider "oci" {

                        auth             = "APIKey"
                       tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
                       user_ocid        = "ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la"
                        fingerprint      = "8f:d8:5c:f7:0d:f8:aa:f9:82:8b:d6:27:82:79:ac:4d"
                       private_key_path = "/home/santoshtan/root_application/privatekey.pem"
                      region           = "eu-frankfurt-1"

                   } 

***

## Now we create variable.tf file

**A map variable stores data in key-value pairs. It is useful when you want to manage multiple related values, such as compartment names, VCN CIDRs, or instance shapes.**

               //syntax
               variable "variable_name" {
                                   type = map(string)

                                        default = {
                                              key1 = "value1"
                                              key2 = "value2"
                                              key3 = "value3"
                                                 }
                                      }


                // New Approach 
                   variable "inst_var" {
                             type = map(object({
                             dev_display_name  = string
                             dev_memory_in_gbs = string
                             dev_ocpus =  string
                            })
                        )
                      }


<img width="929" height="255" alt="7" src="https://github.com/user-attachments/assets/4b0cc05f-b2e2-407f-9275-daffc2a87ab2" />


**Old Appraoch**

                             variable "dev_display_name"{

                          type = string
                          description = "this variable defines display name"
                            }

        variable "dev_memory_in_gbs"{
                         type = string
                         description = "this variable defines memory size"
                          }

             variable "dev_cpu_in_count"{
                        type = string
                      description = "this variable defines ocpu count"
          }

***

## Now anohter file is created 

**terraform.tfvars file**

The terraform.tfvars file is used to assign values to variables declared in variables.tf. Instead of hardcoding values in your Terraform configuration, you keep variable definitions and their values separate, making your code reusable, easier to maintain, and more secure.

**Why Do We Use terraform.tfvars?**

Without a .tfvars file, you would need to:

* Enter variable values manually every time you run Terraform.
* Hardcode values in your Terraform code.
* Pass variables on the command line using -var.

Using terraform.tfvars allows Terraform to automatically load the variable values.


                        terraform-project/
                             │
                             ├── main.tf
                             ├── variables.tf
                             ├── terraform.tfvars
                             ├── provider.tf


                     inst_var = {
                                  instance1 = {
                                                  dev_display_name  = "dev_instance"
                                                  dev_memory_in_gbs = "12"
                                                  dev_ocpus         = "1"
                                               }

                                 instance2 = {
                                                dev_display_name  = "dev2_instance"
                                                dev_memory_in_gbs = "24"
                                                dev_ocpus         = "2"
                                             }
                               }


<img width="663" height="291" alt="6" src="https://github.com/user-attachments/assets/09122552-3ded-407e-a848-6965fb9d2731" />


***

Now again We will open terminal to create the instance by using below commands 


                    terraform init
                         
                     terraform plan 
                       
                     terraform apply 

<img width="1319" height="506" alt="8" src="https://github.com/user-attachments/assets/08498c11-de63-4550-bccc-8ece08ecba9f" />

***

 Now we will destroy the instances using 

                  terraform destroy



<img width="381" height="214" alt="9" src="https://github.com/user-attachments/assets/44a68f19-78ca-44cc-9421-a870b182bb2f" />



<img width="1299" height="373" alt="10" src="https://github.com/user-attachments/assets/8c681246-731c-4cfe-828e-d2515f77aa91" />


***


# From root_application folder we removed provider.tf file to run the code succcessfully 

             
