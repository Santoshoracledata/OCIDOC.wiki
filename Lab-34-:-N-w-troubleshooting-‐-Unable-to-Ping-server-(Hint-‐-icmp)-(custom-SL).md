# N w troubleshooting ‐ Unable to Ping server (Hint ‐ icmp) (custom SL)

## In Oracle Cloud Infrastructure, when a server is not reachable using ping, the issue is usually related to:

**• ICMP traffic blocked**

**• Security rules missing**

**• Route issue**

**• OS firewall blocking traffic**

***

**Ping works using:**

- ICMP Protocol


So OCI must allow ICMP traffic at:

      Security List / NSG level

      Operating System level

***

## Why We Usually Avoid Default Security List

because:

• It is shared by multiple resources

• Changes affect all instances in subnet

• Less secure

• Difficult to manage in production

• Not following security best practices


***

## We create custom Security Lists for:

• Better security

• Separate rules for each application

• Easy troubleshooting

• Controlled access

• Production environment standards


**Example:**

• Web Server → Allow HTTP/HTTPS

• Bastion Server → Allow SSH only

• Database Server → Allow only DB ports

**This follows:**

Least Privilege Principle

**Meaning:**

Allow only required traffic

***

## Steps to Create Security List

**Step 1 :**

Go to VCN -> Select VCN -> Go to security -> Click create Security List

<img width="1345" height="569" alt="sl" src="https://github.com/user-attachments/assets/33d6b25b-88f8-49cc-9d6b-333f8a4915a4" />

***

**Step 2:**

 - Under create security list -> Give name as **Public_sl**

 - Select compartment (Hub_network_compartment)

 - Click create

<img width="1345" height="569" alt="sl" src="https://github.com/user-attachments/assets/003f448f-6823-4ac5-b7c1-fbb0e9000eaa" />

***

<img width="1345" height="659" alt="add sl to prv subnet" src="https://github.com/user-attachments/assets/61850614-e6c5-49bf-b193-a6d7795714f3" />


***

- Now you can define rules to that security list here we first add **ingress Rule** 

-**with Source CIDR =  106.215.180.199/32 (This will change after some time because Public IP will change by Internet Provider )**

-**IP Protocol is TCP**

-**Destination Port is 22**

***

<img width="1363" height="667" alt="ingress" src="https://github.com/user-attachments/assets/34c5327d-4528-43b1-9007-2bb50c150395" />

***

**Now Add Egress Rule **

<img width="1349" height="697" alt="egress" src="https://github.com/user-attachments/assets/eef7625d-5d39-4116-9d90-f676367bee4d" />

***





