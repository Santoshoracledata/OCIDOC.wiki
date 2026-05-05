 Performance monitoring and alerting for CPU and memory usage in Oracle Cloud Infrastructure (OCI) is handled primarily through the native Monitoring service, which ingests metrics from the Oracle Cloud Agent running on compute instances. By configuring alarms for specific thresholds (e.g., >80% usage), you can receive automatic notifications

# Steps to create Alert alarm

- Go to Compute Menu - Instances - Select Instance Compartment (Hub_compute_and_storage_compartment) then click on instance (Bastion-vm)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ce0c5f96-f857-411d-8692-af1c6bc53a89" />

-Go to Monitoring Tab -> Metrics ->CPU utilization -> click on 3 dots and select create an alarm on this query
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c6d3e4f-1bf5-4ac5-a9f6-ad54574e98b5" />

- Define Alarm , Give alarm name and alarm summary 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b9e1629-ac62-4207-ba14-b13fa70b503e" />

- Mertic Description select compartment and metric namespace to oci_compute interval to 15 min
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9d1afb54-b747-44e6-9c9a-f1f04c3ae85c" />

- set Triger rule

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/073518ff-59c9-4d33-b71f-323f89876826" />


- define alarm notification
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/18e87580-82ab-4d94-8a66-46320ebcb1c0" />

- select message grouping and message format 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bb2cae82-004c-4ccd-8ea7-1f2ecd30f792" />

- click on enable this alarm
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a0141934-a333-41a7-b57c-888b6528a41d" />

- Then Click on Save Alarm button 

- Alarm is created 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/530c1ff3-36a6-4aea-b074-20ccfb8f7d9e" />

- to see the alarm is created go to -> observability & Management -> Monitoring -> clcik on alarm defination 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/669c4660-cbc8-4f75-9a48-b1787ca682d9" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9be12715-af0c-4023-af2a-fc85bf5c9e26" />






















