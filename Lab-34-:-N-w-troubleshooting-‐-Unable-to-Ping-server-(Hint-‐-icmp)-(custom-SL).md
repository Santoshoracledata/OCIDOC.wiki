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

Under create security list -> Give name

Select compartment

Click create





