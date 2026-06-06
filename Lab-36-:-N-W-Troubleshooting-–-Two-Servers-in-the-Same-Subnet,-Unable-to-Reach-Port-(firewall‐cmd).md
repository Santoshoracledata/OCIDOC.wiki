# N/W Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

**Scenario**

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

***

# Troubleshooting Steps

## 1. Verify Basic Connectivity


From Server

       ping <Server_Private_IP>

       ping 10.0.0.94

If ping works, network connectivity is fine. Our ping works fine.

<img width="659" height="402" alt="1" src="https://github.com/user-attachments/assets/8b7c1278-b1c6-40c6-9348-3d51ce9139b1" />

***

## 2. Check Port Connectivity

From Source Server:

    telnet <Server_Private_IP> <Port_Number>

Example:

    telnet 10.0.0.94 80


### img 2

<img width="661" height="421" alt="2" src="https://github.com/user-attachments/assets/86fbf1b2-a11e-4ac0-9b05-e6b19c1bd152" />


**Our connection fails, so we have to continue troubleshooting.**

***

## 3. Check firewalld Status

      systemctl status firewalld

Output:

running

If firewalld is running, check firewall rules. Our firewall is active(running).

### img 3

<img width="664" height="417" alt="3" src="https://github.com/user-attachments/assets/00a60f01-beae-4e54-abbb-3669662d77b5" />


***
## 4. Check Allowed Ports

     firewall-cmd --list-ports

Example Output:

80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall

<img width="666" height="420" alt="4" src="https://github.com/user-attachments/assets/99b6fef0-26b5-41f0-b489-4ef2eda0a28f" />


***

## 5. Add Required Port

Example for port 80:

            firewall-cmd --permanent --zone=public --add-port=80/tcp

<img width="890" height="166" alt="5" src="https://github.com/user-attachments/assets/d7ff8058-f4b0-4db1-b260-e9e747b53428" />

***
Reload firewall:

      firewall-cmd –reload

<img width="854" height="148" alt="6" src="https://github.com/user-attachments/assets/458a22be-904b-4317-a858-ec08ef42fe3e" />

***
Verify:

       firewall-cmd --list-ports

Expected:

80/tcp

<img width="877" height="163" alt="7" src="https://github.com/user-attachments/assets/99997a02-f364-4034-a98e-7a1124924acf" />

***
## 6. Test Again

From Source Server:

      telnet <Server_IP> <Port_Number>

      telnet 10.0.0.94 80

Expected:

Connected to <Server_IP>

<img width="871" height="170" alt="8" src="https://github.com/user-attachments/assets/037b1da1-0d1a-4a7d-b5a3-1b7e5c56a9fa" />

***

### Both servers were in the same subnet and ping was working. I verified the service was listening on the required port using telnet . OCI Security List and NSG rules were already configured. Then I checked the Linux firewall using firewall-cmd --list-ports and found the port was not allowed. I added the required port using firewall-cmd --permanent –zone=public --add-port=/tcp, reloaded the firewall, and verified connectivity successfully using telnet.























































