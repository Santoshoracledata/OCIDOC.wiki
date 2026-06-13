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















































