# Advance Modular approach to create instance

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


## provider.tf file


                  provider "oci" {

                                    auth             = "APIKey"
                                    tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
                                     user_ocid        = "ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la"
                                    fingerprint      = "8f:d8:5c:f7:0d:f8:aa:f9:82:8b:d6:27:82:79:ac:4d"
                                     private_key_path = "/home/santoshtan/root_application/privatekey.pem"
                                    region           = "eu-frankfurt-1"

                      } 



# Earlier while creating different environment we are using above modular approach but as per coding standards when we wants multiple instance in each environment like in dev we need 3 instance at that type we have to provide 3 mudules so that 3 instance are created but now we making that also in dynamic way by using loops and terraform.tfvars file lets see the new approach   





