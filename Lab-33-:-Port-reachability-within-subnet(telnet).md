# Port reachability within subnet(telnet)

## Steps to Create Security List

1.Go to VCN and click on security list
(Burger Menu -> Networking-> Virtual cloud Networks -> HUB_NETWORK -> Security )

<img width="1317" height="505" alt="12" src="https://github.com/user-attachments/assets/c35e1e22-3505-4246-a8d9-3b89a5ac758d" />

***

2.Click on 'create security list' and give the name of SL

<img width="1290" height="428" alt="123" src="https://github.com/user-attachments/assets/9ae4e6f1-0fde-4a90-aee9-d161273f5fad" />

<img width="1326" height="527" alt="1234" src="https://github.com/user-attachments/assets/dcdad8fd-4cff-4011-9828-b912d307df47" />

***

3. A custom SL has been created

<img width="1302" height="533" alt="12345" src="https://github.com/user-attachments/assets/23f4cdb4-f7f4-4876-89d7-2656920443c9" />

***

## Now add custom SL and remove default SL from public subnet

1.Go to the VCN and click on subnet

<img width="1324" height="523" alt="123456" src="https://github.com/user-attachments/assets/b810a880-f342-4055-81a5-059371c9d837" />

***

2.Click on public subnet and go to security

<img width="1301" height="499" alt="13" src="https://github.com/user-attachments/assets/b64ee235-52e0-451b-925c-b3c38e601598" />

***

3.Click on Add security list

***
4.Select the custom SL from the dropdown and hit add security list

<img width="1312" height="407" alt="145" src="https://github.com/user-attachments/assets/2a43976e-6c3c-4cb8-8774-ab592785dd10" />

***

5.Custom SL has been added to the public subnet

<img width="1293" height="496" alt="156" src="https://github.com/user-attachments/assets/e0e37d7f-eb60-4bb8-aad1-4689b93bab38" />

***

6.Now remove the default SL

<img width="1327" height="513" alt="54" src="https://github.com/user-attachments/assets/96e82ff7-e406-4362-84aa-2013ef5291c8" />


**Default SL has been removed**

<img width="1318" height="541" alt="65" src="https://github.com/user-attachments/assets/dfbfe492-cfc2-4901-8146-f223572de929" />

***

7.Now we will check if server is reachable

<img width="1305" height="464" alt="bsv" src="https://github.com/user-attachments/assets/69ed1b33-3c38-4036-89ce-e61f1afa2a17" />

***

8. As we can see, we are getting fatal error - connection timed out

<img width="658" height="409" alt="09" src="https://github.com/user-attachments/assets/d24d3b69-779d-42da-8e69-449c6afd1448" />


***

### Now we will add the ingress rule. We need to add a rule for incoming traffic.

9.Go to the custom SL and add ingress rule

<img width="1325" height="483" alt="11a" src="https://github.com/user-attachments/assets/00e387ec-2e9e-4458-840c-0439807aff46" />

***

10.Click on Add ingress rule

<img width="1334" height="472" alt="3213" src="https://github.com/user-attachments/assets/45dbda71-1d39-4009-b17c-f45114463014" />

***

11.Source CIDR will be the IP address of network from which we need to allow login to server

<img width="1352" height="497" alt="whatismyip" src="https://github.com/user-attachments/assets/78cae646-916a-43fe-8fa6-49d4887bf6b4" />

## Note : Laptops Public IP will change after some time so when we again try to connect to putty at each time we have to add public IP of my laptop to Ingress Rule if not added then login via putty to instance will fail 


***

12.Select TCP protocol and Port will be 22 as we are using SSH connection

<img width="1363" height="667" alt="ingress" src="https://github.com/user-attachments/assets/0192f8b0-e158-435a-83c6-1c8976aad13a" />

***

13.Click on add rule and then try to login to server via puTTy

***

14. open putty and login

<img width="662" height="399" alt="1q" src="https://github.com/user-attachments/assets/64ddfaea-5969-4c57-ba99-ba2c9eda508a" />

**Now We can access the server successfully**

***

# Ping command

1.Try to ping google.com, as we can see, it is not responding because there is no egress rule written in our custom SL

<img width="661" height="410" alt="1w" src="https://github.com/user-attachments/assets/74f67c13-f5c9-4191-8d34-44e8ed7a2ad9" />


***

2.Go to the custom SL and add egress rule

<img width="1330" height="517" alt="1s" src="https://github.com/user-attachments/assets/f4931f2a-47f2-461c-9e4a-8e5652f193a2" />

***

3 . As soon as we added egress rule, ping started responding

<img width="655" height="415" alt="1engree" src="https://github.com/user-attachments/assets/9d15d7a8-da70-4db6-a9dc-bd7ac4160b97" />

***

4.Now try to run telnet

<img width="704" height="533" alt="pingtelnet" src="https://github.com/user-attachments/assets/4c7d05fd-2ce8-4a25-8eee-e867a83d14e6" />


***

5.First install the telnet

<img width="1342" height="645" alt="telnetinstall" src="https://github.com/user-attachments/assets/ba4944e1-4e75-47ab-ae2b-9b36b796cd16" />


***

6.Since there is no egress rule with TCP protocol, this telnet command is unable to download files , Add Ingress rule 

<img width="1363" height="619" alt="tcp" src="https://github.com/user-attachments/assets/cf6d0ff2-499d-47e1-9db4-bc16a46fc955" />




***

7. Now try Telnet command again

<img width="1323" height="492" alt="run111" src="https://github.com/user-attachments/assets/a0dc53b3-e8b3-4f11-bf59-d645dde93251" />

***

8. Now again we try to run command telnet to check the port connectivity. and this time we connect with port successfully

<img width="1363" height="733" alt="telnetfinal" src="https://github.com/user-attachments/assets/db0b6051-b025-41a4-b188-150774e61014" />


***

<img width="1312" height="1199" alt="340ebd5e-74c5-454b-8d9f-a737992c9839" src="https://github.com/user-attachments/assets/58205279-80be-459c-bdf4-962b3c1b437d" />


# “In this lab, I validate east-west connectivity between two OCI Compute instances within the same subnet. I use Telnet to test a specific TCP port. If the connection fails, I verify the destination service is listening, the OCI Security List or NSG permits the required port, the OS firewall allows the traffic, and that both instances have valid private-IP connectivity. Since the instances are within the same VCN, traffic uses OCI's local routing rather than an Internet Gateway.”



























































































