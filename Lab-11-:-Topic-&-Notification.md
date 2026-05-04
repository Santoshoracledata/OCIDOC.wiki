# Topic & Notification

- OCI Notifications is a publish/subscribe service used to send automated messages (alerts, alarms, events) to endpoints like email, HTTPS, Slack, PagerDuty, or OCI Functions. It operates by creating a Topic (communication channel) and adding Subscriptions (recipients). It integrates with OCI Monitoring and Events for automated, real-time alerts.

## Key Components and Steps:
- Topic : A unique, named channel created in Developer Services > Notifications.
- Subscription : Links a protocol (Email, HTTPS, PagerDuty) to a topic.
- Process : Create Topic -> Create Subscription -> Confirm Subscription (if required) -> Publish Message/Link to Alarm.

## Key Features:
- Supported Protocols: Email, SMS, Slack, PagerDuty, and HTTPS/Custom URLs.
- Integration: Used for infrastructure alerts (alarms), events (e.g., resource state changes), and service announcements.
- Management: Available via the OCI Console, CLI, and API.Reliability: Low-latency and reliable message delivery.


***
# Steps to Create Topic & Subscription

- Click to Burger Menu Go to Developer Services and click on Notifications
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3b808539-2aa9-4d5b-ae9f-1edab3af68a5" />

***
- Select Compartment St_practice2 (that is root compartment ) then Click on Create Topic Button
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c156859-9132-42aa-a074-82cb475d598b" />

***
- Then Give Topic Name as "Monitoring_devteam_notification" and description as per topic and compartment as st_practice2 then click create 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/33d8143c-8bbe-4fe6-83c0-1fce40987292" />

***
- Then click on topic name 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/93eb0a68-a838-403f-ad86-ff6eb76387c4" />

***
- Then Click on Subscriptions tab 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a500f821-b842-4841-a65a-c0637bc256aa" />


***

- click on Create Subscription and configure subscription by selection protocol email(other options are function, https, pagerduty, slack , SMS ) and click create
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c9503a0-a96e-4baa-bce3-511d85ef0243" />

***

- After that email is send by OCI for subscription when we approve through email then only it will show state Active
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/51a4d7d8-2b3f-4490-ac5e-6e175880fcdc" />


***
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/529dd678-2378-4e2e-8c1c-0024a7ac8de8" />

***
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/58b74f4b-3724-47f9-b8f4-1805d128b0d1" />

***
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c56f4292-99f5-4db7-9baf-cba2da18998a" />




***


 






































