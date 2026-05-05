# Network Component Alert
Network component alerts in Oracle Cloud Infrastructure (OCI) are managed primarily through the Monitoring and Events services to track health, performance metrics, and configuration changes.

## Key OCI Network Components to Monitor 

### You can set up alerts for critical network infrastructure, including:

- Virtual Cloud Network (VCN) & Subnets: Connectivity, state, and changes.
- Internet Gateway, NAT Gateway, Dynamic Routing Gateway (DRG), and Local Peering Gateway (LPG).
- Security: Security Lists and Network Security Groups (NSGs).
- Connectivity: FastConnect Virtual Circuits and Site-to-Site VPN tunnels.
- Traffic: Load Balancer backend set health.

***
 Steps to Create OCI Network Component Alert 

- click on burger menu then go to Observability & Management - >  Event Services -> Rules 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9798f0ca-fccb-4578-b41b-921b2ae489dd" />

- Select root compartment here st_practice2 is the root compartment then click on create rule button
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7031d39f-9ad1-4d26-bb27-3b13c20a5830" />

- then give name to rule 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/21654b44-51f2-46c5-9a07-830570f3f2f7" />

- Rule Conditions select condition as event type , service name as networking , event type as subnet-delete,drg-delete,drg attachment-delete,internet-gateway-delete,nat gatway-delete,netwrok security group - delete, route table - delete , security list - delete, security list - delete, security list - update,route table - update 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ea6a0818-d315-4108-b81e-7f6fd132a5bb" />

- Actions action type -> notification , notification compartment St_practice2 , topic as Monitoring_devteam_notification and click on create rule 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b527406a-bd1b-4435-b383-1624ebf4175d" />


























***
