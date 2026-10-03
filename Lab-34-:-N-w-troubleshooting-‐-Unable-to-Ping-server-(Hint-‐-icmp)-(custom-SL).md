# N w troubleshooting ‐ Unable to Ping server (Hint ‐ icmp) (custom SL)

**In this lab, we will Check connection between two instances over a private network**

1.Lets create one more Bastion_test_server


<img width="1355" height="689" alt="bastiontest" src="https://github.com/user-attachments/assets/a4d3ba9b-b0aa-4778-87c2-d49a1ea6c696" />


***

2.Run the ping command for new instance private ip (Bastion_test_server)

<img width="659" height="251" alt="pingbastionpv" src="https://github.com/user-attachments/assets/70fa3cbd-107f-44c7-b5d5-28f8db978d2a" />


We also need a egress rule because outgoing traffic need to be allowed