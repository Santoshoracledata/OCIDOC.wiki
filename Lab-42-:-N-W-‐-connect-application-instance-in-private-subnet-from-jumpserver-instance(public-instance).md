# N/W - connect application instance in private subnet from jumpserver instance(public instance)


### - Here in draw.io we just mentioned scenario and details of instance with there private and public ip details with cidr 

<img width="1328" height="532" alt="Untitled" src="https://github.com/user-attachments/assets/1facda52-fe00-4f64-b131-a00d83eb19a6" />


***

### - Here 2 server (instance) are involed which are Bastion_server and App-server 

<img width="1314" height="445" alt="1" src="https://github.com/user-attachments/assets/08b31c0c-8e32-412f-9c48-25fda4211000" />


***

### - Which are present in a below subnets 

      App_server is present in private subnet 

      Bastion_server is present in public subnet

<img width="1313" height="520" alt="2" src="https://github.com/user-attachments/assets/dc7acb99-4fce-46c8-bc95-604913dfdd13" />

***

# Steps to check Connection Between Bastion_server(from public subnet) to App_server (from private subnet) 

### 1.Login to the Bastion_server(jump server)using its public ip address

<img width="665" height="413" alt="3" src="https://github.com/user-attachments/assets/e6568d8b-184a-43b4-9e8b-2618a4a2cabe" />


***

2. Now Add Ingress Rule to the Private Subnet 
 
**Here Traffic is coming to the private subnet from public subnet**

  - For Ping command Allow ICMP traffic from public subnet CIDR
  - And Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1329" height="591" alt="4" src="https://github.com/user-attachments/assets/25d83718-d210-47c5-b60b-9f6d1d184ddd" />

***

<img width="1333" height="181" alt="5" src="https://github.com/user-attachments/assets/a7e8e51f-b261-4a9b-a881-68476d04c785" />

***

### 3. Add Egress rule to the public subnet 

To allow outbound communication from the Bastion_server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow ICMP traffic to the Private Subnet CIDR for Ping connectivity

• Allow TCP Port 22 (SSH) to the Private Subnet CIDR for SSH connectivity.

<img width="1345" height="581" alt="6" src="https://github.com/user-attachments/assets/5946b01b-1937-4636-b32c-82878000affd" />


***
### 4.Verify Connectivity Between Bastion_Server to App_server using below command in putty

        ping <Application_Instance_Private_IP>
        
         ping 10.0.0.176

<img width="653" height="351" alt="8" src="https://github.com/user-attachments/assets/c769e32d-d982-442e-ba46-7c8f96ade1f1" />

***

<img width="1361" height="607" alt="7" src="https://github.com/user-attachments/assets/b64df489-671c-448f-acc6-672bb3cdb38c" />

***

**- Ping Command is successfull**

**- Now verify SSH port reachability using telnet:**

              telnet <Application_Instance_Private_IP> 22

              telnet 10.0.0.153 22

<img width="651" height="397" alt="9" src="https://github.com/user-attachments/assets/ee7c9ef6-3598-440d-9668-6f7f1ae4bcd3" />

**-Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.**

***

### 5.Create a Directory and Store the SSH Private Key

**Create a directory on the Jump Server to store the SSH private key securely.**

                
                mkdir keys

            
<img width="655" height="419" alt="11" src="https://github.com/user-attachments/assets/f251487c-fa79-488a-8e97-9d1172ca5cae" />


***

- Navigate to the directory and create a file with the .pem extension. Paste the private key content into the file and save it.

         cd keys

         vi privatekey.pem

<img width="891" height="715" alt="12" src="https://github.com/user-attachments/assets/6bff001b-e91e-496c-ba78-13c2a3e6fed1" />

***


<img width="820" height="296" alt="0" src="https://github.com/user-attachments/assets/1c74349d-93da-4e2f-8c85-d271cafd166e" />

***

<img width="957" height="278" alt="00" src="https://github.com/user-attachments/assets/6450e179-10f2-4361-8bfb-9081adf5c2f9" />

***



**Assign the appropriate permissions to the private key file to ensure secure SSH authentication.**

         chmod 600 <path of file>

         chmod 600 /root/keys/privatekey.pem

<img width="651" height="231" alt="13" src="https://github.com/user-attachments/assets/983e2d95-a15c-4629-bdee-ff8d776db288" />

***

### 6.Now try to connect from bastion server to app server 

Before that use PWD command to check the path of the private key created using command pwd 

              pwd

<img width="783" height="351" alt="14" src="https://github.com/user-attachments/assets/1a58a7f1-f28f-4889-bfd9-8e4544ce24ba" />


**Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.**

             ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
            
             ssh -i /root/keys/privatekey.pem opc@10.0.0.176

<img width="1121" height="493" alt="15" src="https://github.com/user-attachments/assets/3bf1a777-841a-4cef-a24d-6d02eec5a058" />

# We are Successfully login to the App Server from Bastion Server









