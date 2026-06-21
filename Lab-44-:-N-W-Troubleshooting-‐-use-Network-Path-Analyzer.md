# N/W Troubleshooting - use Network Path Analyzer

**A Network Path Analyzer is a diagnostic tool that examines routing and security configurations to trace traffic paths between source and destination endpoints without sending actual data. It quickly isolates connectivity issues, identifying missing route rules or restrictive firewall policies**


### Key Benefits
* No actual traffic required for analysis.

* Visualizes the network path between source and destination.

* Identifies routing issues such as missing or incorrect route rules.

* Detects security policy blocks in Security Lists and NSGs.

* Speeds up network troubleshooting and reduces downtime.

* Provides recommendations to resolve connectivity problems.


***


### Common Use Cases
* Troubleshooting VM-to-VM communication issues.

* Verifying connectivity between subnets.

* Diagnosing access problems to databases or load balancers.

* Checking internet connectivity through gateways.

* Validating network changes before deployment.

***

### Simple Example

**Suppose an instance in a private subnet cannot connect to a database server. Network Path Analyzer can:**

- Trace the expected network path.
- Check route tables along the path.
- Verify Security List and NSG rules.
- Identify where traffic is being blocked.
- Suggest the configuration that needs to be updated.


***

### In short: Network Path Analyzer is an OCI troubleshooting tool that analyzes routes and security policies to find the root cause of network connectivity issues without generating actual network traffic.


***

### How It Works
      

    Source Instance
       │
       ▼
    Route Table Check
       │
       ▼
    Security List Check
       │
       ▼
    NSG Check
       │
       ▼
    Gateway Check
       │
       ▼
    Destination Resource


**NPA analyzes every component in the path and reports where traffic is allowed or blocked.**


***

## Unlike tools such as Ping or Telnet, Network Path Analyzer does not send actual network traffic. Instead, it examines OCI network configurations and identifies potential connectivity issues.


**NPA vs Ping vs Telnet**

Feature | Network Path Analyzer | Ping | Telnet
-- | -- | -- | --
Sends actual traffic | No | Yes | Yes
Checks routing | Yes | No | No
Checks Security Lists | Yes | No | No
Checks NSGs | Yes | No | No
Tests port connectivity | Yes | Limited | Yes
Identifies exact block point | Yes | No | No


***

## Advantages

* No impact on production traffic.
* Faster troubleshooting.
* Identifies routing and security issues.
* Provides detailed analysis.
* Works across OCI networking components.
* Saves troubleshooting time.

***
# Steps to Use Network Path Analyzer in OCI

1. Sign in to OCI Console.

2. Navigate to Networking.

3. Select Network Path Analyzer.

4. Click Create Path Analysis.

5. Select:
   >  Source resource

   >  Destination resource

   >  Protocol (TCP/UDP/ICMP)

   >  Port number

5. Click Analyze.

6. Review the results and recommendations.


***

### - Step 1,2,3

<img width="1353" height="571" alt="1" src="https://github.com/user-attachments/assets/5210c33f-ea06-4c95-8f84-979c026071b1" />

***

### - Step 4 -> Click Create Path Analysis

<img width="1337" height="591" alt="2" src="https://github.com/user-attachments/assets/cf08f534-1e8b-4927-89ce-125256a5a360" />

***

<img width="1329" height="529" alt="5" src="https://github.com/user-attachments/assets/fcdb7b96-aaad-447c-86b7-b7b494bcd8e7" />

***

<img width="1281" height="435" alt="4" src="https://github.com/user-attachments/assets/85dff772-c05d-48e7-ba35-a8ab63c9e51c" />

***

<img width="1301" height="503" alt="6" src="https://github.com/user-attachments/assets/b2ebbdce-e6da-4fb2-bab3-d63b7e275e1c" />

***

<img width="1307" height="177" alt="7" src="https://github.com/user-attachments/assets/5dd1d3fd-ccc7-4c72-a536-2c83fe43099f" />

***

<img width="1349" height="525" alt="9" src="https://github.com/user-attachments/assets/d251b74f-9af8-4963-bdfc-d6d74e63eb6c" />

***

<img width="1343" height="617" alt="10" src="https://github.com/user-attachments/assets/7888c510-d56c-4cd6-903a-aadbae633e56" />


***

<img width="1325" height="613" alt="11" src="https://github.com/user-attachments/assets/31dec4af-056e-422a-bdaa-d1deaa03e4f4" />




