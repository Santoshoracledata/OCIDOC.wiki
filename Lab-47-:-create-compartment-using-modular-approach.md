# create compartment using modular approach

- Create a folder Root_compartment

<img width="196" height="104" alt="1" src="https://github.com/user-attachments/assets/9dc36097-cb94-42cb-a396-d5588fd4c944" />


***

# - Add main.tf file

           resource "oci_identity_compartment" "App_compartment" {
  
                               compartment_id = var.compartment_ocid
                               name = var.compartment_name
                               description = var.compartment_description
                               enable_delete = true
             }

***

<img width="203" height="97" alt="3" src="https://github.com/user-attachments/assets/2850c0e8-2e83-4a00-9868-771d6c374a54" />
<img width="787" height="235" alt="2" src="https://github.com/user-attachments/assets/a2c2c4dc-7b8b-4d1b-a748-eb16f92fa0e7" />

***

# - Add provider.tf file 

<img width="1107" height="361" alt="4" src="https://github.com/user-attachments/assets/f0e004dc-f66d-458e-b7c7-da7086c16207" />

***
# Add privatekey.pem file

<img width="915" height="361" alt="5" src="https://github.com/user-attachments/assets/82090c67-f04e-4a6a-bfba-3e7ceaaf72fc" />

***

# Create variabel.tf file

<img width="669" height="343" alt="6" src="https://github.com/user-attachments/assets/d3e5ac4e-2123-486f-8883-840e29ce8dc3" />

***

# Now we create compartment "Myntra" where compartment folder contains two files

**1.compartment.tf**

**2.provider.tf**

<img width="225" height="82" alt="7" src="https://github.com/user-attachments/assets/f1e64dd4-55a9-4682-937b-a6db5a003a7d" />

***
# compartment.tf file

**here we take compartment_ocid of St_practice2 compartment**

      module "App_compartment"{
                 source = "/home/santoshtan/root_compartment"
                 compartment_ocid = "ocid1.compartment.oc1..aaaaaaaaln7jmqar4x7jnkwqydssmyat34vm2fh7tncilbd5s4phtjtjz3qq"
                 compartment_name = "Myntra"
                 compartment_description = "This compartment for Myntra compartment"
                 enable_delete = "true"
                    }

<img width="1038" height="332" alt="8" src="https://github.com/user-attachments/assets/bc720f8c-dec9-46b4-86a0-2c369f655d2f" />

***

# Now go to compartment.tf file and right click `open integrated terminal`

<img width="517" height="387" alt="9" src="https://github.com/user-attachments/assets/a3111475-48f8-4f57-b9e9-91ba72a5854a" />


# Now Run Below Commands to create `Myntra `compartment

             Terraform init


             Terraform Plan


             Terraform apply


<img width="1309" height="439" alt="10" src="https://github.com/user-attachments/assets/bb089473-9837-48e4-82d0-24d2375bda9d" />

***

<img width="977" height="437" alt="11" src="https://github.com/user-attachments/assets/da2db389-782d-40dc-95be-fc3f36aee546" />


***

# Now we are going to ADD TWO sub compartments under Myntra compartment So to gain this result we only need to add OCID of Myntra to child compartments
      
    ocid1.compartment.oc1..aaaaaaaadtsrujng3s5nooeymhchfjnd4mwi6zuatlsp4f2o6igiea57fdmq  // Myntra compartment OCID id 


# Here under Compartment folder we add file `Myntra_sub_compartment.tf`

- Then we add two modules for two sub compartments

<img width="224" height="181" alt="12" src="https://github.com/user-attachments/assets/1816ee55-2b26-4695-ac8d-8be78115cca6" />

## Myntra_compute_storage

             module "Myntra_compute_storage"{
                           source = "/home/santoshtan/root_compartment"
                           compartment_ocid = "ocid1.compartment.oc1..aaaaaaaadtsrujng3s5nooeymhchfjnd4mwi6zuatlsp4f2o6igiea57fdmq" // Myntra OCID
                           compartment_name = "Myntra_compute_storage"
                           compartment_description = "This compartment for Myntra_compute_storage"
                           enable_delete = "true"
               }


***

## Myntra_network


                    module "Myntra_network"{
                         source = "/home/santoshtan/root_compartment"
                         compartment_ocid = "ocid1.compartment.oc1..aaaaaaaadtsrujng3s5nooeymhchfjnd4mwi6zuatlsp4f2o6igiea57fdmq"//// Myntra OCID
                         compartment_name = "Myntra_network"
                         compartment_description = "This compartment for Myntra_network"
                        enable_delete = "true"
                 }

***

<img width="919" height="319" alt="13" src="https://github.com/user-attachments/assets/51de67f7-495c-433d-8d62-741ca55afebf" />

***

# Now Go to Myntra_sub_compartment and right click and open terminal and run below commands to create sub compartment

                   Terraform init


                   Terraform Plan


                   Terraform apply


After Performing above commands we created sub compartments under Myntra 

<img width="1265" height="433" alt="subcompartments" src="https://github.com/user-attachments/assets/d732210f-e7b6-4a12-a448-0eeb8a7b0b24" />


***

# - Now in reverse order we run Terraform Destroy Command on specific terminal and delete the child comparment (Myntra_storage and Myntra_network) and parent compartment (Myntra)

         Terraform Destroy

***

<img width="1161" height="489" alt="14" src="https://github.com/user-attachments/assets/5e3a2136-69a9-4ca3-9891-4da2ed073d6c" />





