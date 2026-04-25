# Users & Gropus

- In Oracle Cloud Infrastructure (OCI), users and groups are part of Identity and Access Management (IAM) and are used to control who can access what in your cloud environment.

- OCI Users and Groups are core components of identity and Access Management (IAM)
- Users (individual identities) are added to Groups, which are then assigned policies to grant specific permissions (e.g., managing networking). A user can   belong to multiple groups.

## Key Concepts
- Identity Domains: OCI now uses domains (default or custom) to organize users and groups.

- Users: Individual employees or machines needing access. They are created with a username and email, triggering a welcome email for password setup.

- Groups: A logical collection of users, essential for managing permissions at scale rather than individually.

- Policies: Rules that give groups access to specific resources (e.g., Allow group <group_name> to manage all-resources in tenancy).

## Managing Users and Groups in OCI Console 

- Navigate: Open the navigation menu and select Identity & Security > Domains. Select your domain (usually "Default").

- Create Groups: Select Groups > Create group. Enter a name (e.g., network-admins) and description.

- Create Users: Select Users > Create user. Enter name, email, and optionally assign them to groups immediately.

- Assign Users to Groups: Go to the group details page, click Add User to Group, select the user, and apply.

- Assign Policies: Go to Identity > Policies to create policies that empower the group to perform actions.

# Steps To Create Users and Group

-  Go to Burger Menu then click identity and security menu and select domain 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/21cd6e5a-96be-446b-a5ae-f4b27d4d33d0" />


***


- Then click on default domain
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6dfc70c4-e994-42a8-aee9-fb15e3d09339" />

***

- click on User Management Tab and click on Create button (this is the place where users are created , we can create multiple users are per our requirements)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9464e4d4-0177-408f-ad05-d65166295da8" />

***

- while creating users first name, last name and email is asked after putting this details the particular user got the mail to create his login on mail , then click on create , user are created , here i created 3 users are per department prod user, dev user and test uses they are grouped  in particular groups here production group , development group , test groups are created and particular users are assigned to that groups 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dfe1a2c7-b4d3-4e9e-9bd8-63389e4983a7" />

***

- below users groups are there from here we can create groups , here production, test, development groups are already created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/067f3b70-a578-45af-adc9-0fbb16929265" />

***

- You can click to particular group then click of assign users to group button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0dcc0d21-5718-4da9-a600-e98e544be12a" />

***

- In this way users are created and assigned to particular group

- Here May on may not be a single user can be assigned to multiple groups are per requirement 

 







