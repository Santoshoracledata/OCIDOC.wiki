# N/W Troubleshooting – Two Servers in the Same Subnet, Unable to Reach Port (firewall-cmd)


## Scenario

**• Server A and Server B are in the same subnet.**

**• Ping is working between servers.**

**• OCI Security List / NSG rules are already configured correctly.**

**• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).**

**• Issue may be due to Linux Firewall (firewalld) on the target server.**


***

## Steps to Resolve the Problem

### 1. Verify Basic Connectivity

**From Server**

    ping <Server_Private_IP>

    ping 10.0.0.0.94

If ping works, network connectivity is fine. Our ping works fine.

<img width="655" height="415" alt="image" src="https://github.com/user-attachments/assets/e311b6a4-f82c-4c15-a3d0-38e9ba3402db" />

***

### 2. Check Port Connectivity

From Source Server:

     telnet <Server_Private_IP> <Port_Number>

Example:

     telnet 10.0.0.94 80


<img width="656" height="417" alt="image" src="https://github.com/user-attachments/assets/1b5b6b62-9577-4422-9ff7-3306287f5568" />


**Our connection fails, so we have to continue troubleshooting.**

***

### 3. Check firewalld Status

    systemctl status firewalld


Output:

running

If firewalld is running, check firewall rules. Our firewall is active(running).

<img width="664" height="410" alt="image" src="https://github.com/user-attachments/assets/1c086d52-30bc-440f-8003-d4e014c760af" />

***

### 4. Check Allowed Ports

       firewall-cmd --list-ports

80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall

<img width="650" height="181" alt="image" src="https://github.com/user-attachments/assets/d0423fdb-1d35-4424-a816-dbf5c4f2163b" />

***

### 5. Add Required Port

Example for port 80:

       firewall-cmd --permanent --zone=public --add-port=80/tcp

<img width="656" height="409" alt="image" src="https://github.com/user-attachments/assets/dcd71505-07a7-4532-9bf3-c9d1ec33a1a6" />


***

Reload firewall:

         firewall-cmd --reload

<img width="650" height="209" alt="image" src="https://github.com/user-attachments/assets/044a3eec-e159-46aa-b788-32e7196d5784" />


***

Verify:

       firewall-cmd --list-ports


Expected:
80/tcp

<img width="638" height="395" alt="image" src="https://github.com/user-attachments/assets/be4ca410-7d60-46c2-93f7-890233a354d3" />


***

### 6. Test Again


From Source Server:

        telnet <Server_IP> <Port_Number>

        telnet 10.0.0.94 80


Expected:

Connected to <Server_IP>

<img width="659" height="402" alt="image" src="https://github.com/user-attachments/assets/650d1a70-db2a-4fe4-93ce-d00244e75211" />

***

### Both servers were in the same subnet and ping was working. I verified the service was listening on the required port using telnet . OCI Security List and NSG rules were already configured. Then I checked the Linux firewall using firewall-cmd --list-ports and found the port was not allowed. I added the required port using firewall-cmd --permanent –zone=public --add-port=/tcp, reloaded the firewall, and verified connectivity successfully using telnet.













































