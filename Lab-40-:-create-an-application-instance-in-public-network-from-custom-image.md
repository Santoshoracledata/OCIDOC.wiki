# create an application instance in public network from custom image

## What is a Custom Image?

**A Custom Image in Oracle Cloud Infrastructure (OCI) is a snapshot of an instance's boot disk that contains your specific operating system configurations, installed software, and data. It allows you to package a perfectly configured environment to deploy new, identical compute instances instantly.**

**A Custom Image is a reusable copy of an existing OCI instance that contains:**

* Operating System (OS)

* Installed Software

* Applications

* Configuration Files

* Packages

* System Settings


**_A Custom Image is a template of a fully configured server that can be used to create new instances with the same configuration._**


***

## Why Do We Create a Custom Image?
If we need to create multiple servers with the same setup, installing and configuring everything manually on each server would take a lot of time.

By creating a Custom Image, we can reuse the existing server configuration and quickly launch new instances.

**Benefits**

* Saves deployment time

* Ensures consistent configuration

* Reduces manual effort

* Minimizes human errors

* Enables faster server provisioning

***

## What Is a Custom Image Used For?

**1. Application Deployment**

When a server already has all required software and applications installed, a Custom Image can be used to create additional servers with the same setup.

Example:

Server-1

       ├── Apache
       ├── Java
       ├── Tomcat
       └── Application


**Create a Custom Image and launch:**

Server-2

Server-3

Server-4

with the same configuration.


**2. Backup and Recovery**

A Custom Image can serve as a backup of a configured server. If the original server fails or is deleted, a new instance can be launched from the image.

**3. Scaling**

When application demand increases, additional instances can be created quickly from the Custom Image instead of configuring new servers from scratch.


**4. Disaster Recovery**

In the event of server failure, a replacement server can be deployed rapidly using the Custom Image.

***


## When Do We Use a Custom Image?


**Scenario 1: Multiple Identical Servers Are Required**

When several servers need the same operating system, software, and configuration.

**Scenario 2: Software Is Already Installed**

When the source server already contains:

* Java

* Apache

* Tomcat

* Python

* Monitoring Tools

* Business Applications

and we want the same setup on new servers.

**Scenario 3: Training and Lab Environments**

To quickly create multiple machines with identical configurations for training or testing purposes.

**Scenario 4: Production Environments**

To maintain standardization and consistency across production servers.

***

## What Gets Copied in a Custom Image?

**Included**

* Operating System

* Installed Packages

* Applications

* Configuration Files

* Data stored on the Boot Volume

**Not Included**

* Public IP Address

* Private IP Address

* VCN

* Subnet

* NSGs

* Security Lists

* Network Configuration associated with the original instance

***

## Scenario

An existing OCI instance already has the required software installed and configured. The goal is to create a Custom Image from this server and then launch a new application instance using that Custom Image.


## Step 1: Verify required Software's Installed on the Source Instance

- Here we check the list of installed software using below yum command 

      yum list installed <software/service name>

      yum list installed unzip telnet curl firewalld httpd


<img width="657" height="417" alt="1" src="https://github.com/user-attachments/assets/558c71b1-c30e-4c71-8de7-dbbe614be4d6" />


***

## Step 2: Create a Custom Image

**Navigate to:**

OCI Console → Compute → Instances → Select the Source Instance

**Click:**

Actions→ More Actions → Create Custom Image

<img width="1322" height="531" alt="2" src="https://github.com/user-attachments/assets/684a0a7d-a033-457b-b8b9-27bd66ea1a70" />



**Provide:**

Name: bastion_hardened_image_12062026

Compartment: Select Required Compartment

Click:

Create Custom Image


<img width="1338" height="491" alt="3" src="https://github.com/user-attachments/assets/b22811ca-a1c7-419b-a5af-80940b96adb7" />


Verify:

State = Available

<img width="1353" height="564" alt="4" src="https://github.com/user-attachments/assets/9940cc9d-08d5-46f1-9e77-918b32c960be" />

***

Step 3: Launch a New Instance from the Custom Image
Navigate to:

Compute → Instances → Create Instance

Enter:

Instance Name: new_server_withcustomimage

<img width="1314" height="398" alt="5" src="https://github.com/user-attachments/assets/2e266544-16dd-422e-ae6d-7a040027018f" />


***

**Under Image and Shape:**

**Change Image**

→ My Images

→ Select bastion_hardened_image_13062026

Select the required shape as per requirement.

<img width="1285" height="359" alt="6" src="https://github.com/user-attachments/assets/435d9254-f990-4d40-828e-b3c35a146c92" />

***

<img width="1034" height="467" alt="7" src="https://github.com/user-attachments/assets/4ef413b8-a454-4cec-b1c4-9aa3a1d98354" />

***

<img width="1050" height="308" alt="8" src="https://github.com/user-attachments/assets/f9f0688b-0d8c-4a65-b2ca-31c405d26b6e" />

***

<img width="1064" height="473" alt="9" src="https://github.com/user-attachments/assets/3764bddf-392d-4c3d-b4f9-7c243ad07f0c" />


**Fill all the required details**

**And Click Create**


<img width="886" height="625" alt="10" src="https://github.com/user-attachments/assets/4916499a-a963-4c28-8201-57375b666f7d" />


***
## Step 4: Connect to the New Instance


Connect instance via putty

And verify the security softwares


<img width="659" height="434" alt="11" src="https://github.com/user-attachments/assets/e042eea1-ec4e-4041-ba95-8de165412937" />


***

**Validation**

* Installed software verified on source server

* Custom Image created successfully

* Custom Image state is Available

* New instance launched from Custom Image

* Public IP assigned

* SSH access successful

* Software and configurations inherited from Custom Image

* Application accessible on the new instance


***


### A Custom Image in OCI is a reusable template created from an existing configured instance. It contains the operating system, installed software, applications, and configuration settings. Custom Images are used to quickly deploy identical servers, maintain configuration consistency, reduce deployment time, support scaling, and simplify backup and disaster recovery processes


































