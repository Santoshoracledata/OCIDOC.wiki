# Planning Create VCN, 1 subnet using terraform

* Hub VCN 10.0.0.0/24
* Spoke VCN amazon_vcn — 10.0.1.0/24
* Application private subnet amazon_pvt_subnet — 10.0.1.0/25
* ~60 planned instances and CIDR capacity validation
* Future Subnet 1 — 10.0.1.128/26
* Future Subnet 2 — 10.0.1.192/27
* Future buffer — 10.0.1.224/27
* amazon_rt route table marked blank
* amazon_sl security-list rules
* SSH TCP/22 flow from Hub Jump Server
* Current vs. future DRG/LPG connectivity
* Internet/NAT/Service Gateway current-state notes
* Validation checklist
* Architecture screenshot as evidence
* Formal sign-off section

***
# OCI SPOKE VCN PROOF OF DESIGN & CONFIGURATION

## 1. Executive Summary
This document records the network design and current configuration represented in the provided OCI architecture diagram. The design consists of an existing Hub VCN with CIDR 10.0.0.0/24 and an Application Spoke VCN named amazon_vcn with CIDR 10.0.1.0/24. The Spoke contains a private application subnet sized as /25 for approximately 60 planned instances, two future-reserved subnets, and a future buffer block. The current route table is intentionally blank and the design does not currently include an Internet Gateway, NAT Gateway, DRG or Service Gateway.

***

## 2. Source Evidence
The following screenshot was supplied as the source evidence for this document. The statements in this document are derived from the architecture and configuration information visible in the supplied diagram.

<img width="1035" height="858" alt="image" src="https://github.com/user-attachments/assets/7d2e8994-47c6-48e6-8487-075de38370f7" />

***




<img width="1536" height="1024" alt="6e009366-94b9-4ec3-b6bb-c1034706a34d" src="https://github.com/user-attachments/assets/1dca9a43-81c9-4154-9ced-4aa36d3257f4" />




