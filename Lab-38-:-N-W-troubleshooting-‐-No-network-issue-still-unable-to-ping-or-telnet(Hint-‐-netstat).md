# N/W troubleshooting - No network issue still unable to ping or telnet(Hint - netstat)

- In this lab, we will troubleshoot the complete connectivity issue between two servers. We will establish the response on a particular port.

***

### - Here we are trying to connect between to server from Bastion_server (Source) to Bastion_destination_server

<img width="1287" height="353" alt="1" src="https://github.com/user-attachments/assets/cfa8632a-20d3-4dfa-b799-a22c64b47ecc" />


***

**1.Login both the servers using puTTY.**

<img width="1017" height="319" alt="2" src="https://github.com/user-attachments/assets/4735e025-2622-4a18-a460-77cefc12813d" />


***

**2.ping the bastion destination server from bastion server (source)**

       ping 10.0.0.6

<img width="488" height="320" alt="3" src="https://github.com/user-attachments/assets/d6ea1651-bca7-402d-9073-47dbbd336e3d" />

***

**3.Next we will telnet on port 80**

      telnet 10.0.0.27 80

<img width="481" height="315" alt="5" src="https://github.com/user-attachments/assets/1e2b87b1-b5fd-4904-baea-873491de0f54" />

***

**4.It says connection refused so next we will check the allowed ports in the SL**



<img width="1299" height="421" alt="6" src="https://github.com/user-attachments/assets/4b5a5ea1-37d4-4188-bd5b-a30f9e0ab664" />

<img width="1288" height="429" alt="7" src="https://github.com/user-attachments/assets/0b2c9db7-102c-4fab-9f2d-5360a0cd9b3a" />


***

**5.Now, port 80 is allowed in egress rule for destination so we will again check the telnet**

<img width="475" height="309" alt="8" src="https://github.com/user-attachments/assets/d470c357-5a9a-47ac-8673-01745ab4b39c" />

***

**6.Again, the same error, now we will check the server-level firewall status and allowed ports**

<img width="587" height="314" alt="9" src="https://github.com/user-attachments/assets/a7b2bc9e-a093-4a21-8301-22bd89f7bf07" />

<img width="586" height="320" alt="10" src="https://github.com/user-attachments/assets/e2bf9106-dd18-47bc-a759-2d21b0239c1c" />


***

**6.As we can see the firewall is active and port 80 is also allowed**

<img width="458" height="69" alt="11" src="https://github.com/user-attachments/assets/0207bd57-026e-4f7d-b4c0-b0413c54f24a" />



Still unable to connect to port 80

Since the connection is refusing, it means no application is running on the server, so we'll start the application on the server.

***
Since the connection is refusing, it means no application is running on the server, so we'll start the application on the server.

1.execute this command

       netstat -plan | grep -i 22
       netstat -plan | grep -i 80



<img width="598" height="326" alt="12" src="https://github.com/user-attachments/assets/7debf598-399a-484a-88dc-385f2294be8d" />
<img width="593" height="401" alt="13" src="https://github.com/user-attachments/assets/2c4afbd5-3371-45b7-b665-10963c020774" />

***

**2.Now we will install httpd**

        yum install httpd


<img width="593" height="404" alt="14" src="https://github.com/user-attachments/assets/23fc2ef3-fefe-4187-b1b7-38f17a7cced7" />


***

3.httpd has been installed so now we will check the status first

<img width="580" height="400" alt="15" src="https://github.com/user-attachments/assets/ad4d8ee1-508e-43a4-a14e-c7da05150625" />

***

**4.As we can see, httpd is dead, let's start it**

<img width="589" height="399" alt="16" src="https://github.com/user-attachments/assets/09bf7106-dfe9-4af2-b7d4-ce22f6009ffb" />

***

**5.As we can see that this application is listening on port 80, now telnet on port 80**


<img width="486" height="316" alt="17" src="https://github.com/user-attachments/assets/f2392e84-2a2e-4721-b53c-02c51b6b1954" />

**Connection Done Successfully**

***

### We are trying to connect port 80 to destination server but by default port 80 is assigned to Webserver so to run normal server as a webserver we need to install apache (http) software on that pertuicular server so afer installing that appache software connection is running properly .






