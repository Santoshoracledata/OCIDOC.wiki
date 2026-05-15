# Create Block volume with Backup

- Click on Burger Menu Then select storage menu then Block storage then Block Volumes
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d9f54da3-463c-4a56-bea2-0df9c24ba3f6" />

***
- Then select a particular compartment here hub_compute_and_storage_compartment and then click on Create Block Volume Button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/44e1091b-9834-4ee9-b224-4146b95c81fd" />

***
- Give name to block volume Here we are giviong name as Bastion_Block because we are creating block volume for Bastion Server and hub_compute_and_storage_compartment compartment and Avaibility Domain AD as AD1 (if try to select another AD then the boot volume will not create it will only take the AD which will elected at the time of Instance Creation)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/111b5d1b-0f5a-4c11-b6c1-5ca375f7b22c" />

***
- Then select Volume size and performance as Custom as change volume size to 50 (Default it is 1TB), This service is chargable and it will cost as per size we can take i.e charges based on creation not on consumption 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4b662bd9-f07e-4caf-9af3-b61b8000a11b" />

***
- The Backup policies select hub_compute_and_storage_compartment  and backup policy as Gold 
There are 3 backup policies are there generally in real time everyone prefer gold backup policy because the data is more important as they are moving to Cloud
 
**Gold - Daily incremental backups at midnight. Retain 7 days. Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.)**

**silver - Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.)**

**Bronze - Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/51f08cab-93ee-46c2-9b4c-28f5a199aa02" />

***
- Then Volume Encryption keep select the 1st option "Encrypt using oracle-managed keys" Here All encryption is managed by oracle After this then click on create Block Volume Button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5a38c501-7653-4c32-a72d-a8681c415e93" />

***
- To see the block volume is created go to storage menu then block volume and then here you will see the created block volume as Bastion_Block
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c3e6bd2-8f34-4a49-b9e9-a992dfceeeb1" />

***
- Then Click On Bastion_Block and Select a attached Instances Tab 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/17ed2e77-c7d3-4cab-ab88-4f131b64bbdb" />

***
- Here we can attach this block volume to a particular instance then click on Attach Instance Button Then will get **Attachment type** option keep it as **iSCSI** and **Access Type as Read/Write**
iSCSI is a Universal Protocal and it can be used with any Operating System Except Windows Generaly we go with iSCSI
Paravirtualized is only work with Oracle Linux

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0e23b40d-abfa-4dc7-824f-195831454711" />

***
- Then Select Instance We will choose already created instance as Bastion-Server then Click on Attach Button 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a0f7285-b256-49ce-8f20-f7eb604bdb48" />

***
- Then a Bastion-Block volume is attached to a Bastion-Server
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4d9b95af-a4e0-4325-a59a-efe3e8dca4e9" />

***
- Then Go to Putty Copy the IP address of Bastion Server and Insert in Putty (Public IP address 130.61.76.15)
<img width="459" height="449" alt="puttyipinsertion" src="https://github.com/user-attachments/assets/c46307cd-e184-4187-8d54-075c5a3603f4" />

***
-Then Go to Connections -> SSH -> Auth -> Credentials -> then upload Private Key which is converted to PPK format using Puttygen application then click on Open 

<img width="460" height="453" alt="puttyuploadprivatekeynew" src="https://github.com/user-attachments/assets/416be499-57e1-4961-a9d3-7b16512bb383" />

***
- Then We login a to bastion server username as OPC and write command as $ sudo su - root to rusome commands 
<img width="667" height="420" alt="commandprompt1" src="https://github.com/user-attachments/assets/8d060255-1baa-4b70-aba6-2b2c7913515c" />

***
- Then write a a command lsblk - this command will shows volumes in your instance here only one volume is showing sda 100 GB 
<img width="659" height="414" alt="blockvolume100" src="https://github.com/user-attachments/assets/21f62ac0-254b-4aef-ac31-d43ba50ba81b" />

***
- But We are created boot volume as 50GB Now We will attach Block Volume to this volume -> go to Oci console -> Block Volume Bastion-Block -> go to Attached Instances -> 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ffc2eaff-86ea-4993-9197-be930d55dd52" />

***
- Then click on right side 3 dots and select iSCSI IPv4 commands & information
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/37a842ec-ef9e-47c6-bdc1-5e7b28d521b4" />

***
- Then Copy attach Commands one by one to putty to attach boot volume to volume 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6384568d-ada8-40ce-8057-892321167252" />

***

- Then In putty we got the successfull message that is the boot volume is attached to volume 

<img width="1181" height="511" alt="puttyattachcommands" src="https://github.com/user-attachments/assets/ff352765-82b1-4c73-8bca-df5fbd820c6b" />

***
- Then Again we run the command lsblk to see the attached boot volume of 50 GB 
<img width="672" height="421" alt="50gbattachedsda" src="https://github.com/user-attachments/assets/92f8db9b-1bfc-4076-849e-7462e9e60234" />

***
- Mounting Block Volumes for Immediate Use (Below are the process and steps to create block volume )
    
<img width="418" height="579" alt="bv_mounting_process" src="https://github.com/user-attachments/assets/520aca0d-4b5e-41eb-880f-25f0ebddde40" />

***

Create a new partition
Format the Disk

Run fdisk /dev/sdb command , and type m for help

fdisk /dev/sdb

<img width="633" height="611" alt="fdisk" src="https://github.com/user-attachments/assets/deb02e63-42a0-44f2-84dd-53e12cdb7e70" />

<img width="451" height="646" alt="m command action" src="https://github.com/user-attachments/assets/46a4fe41-9892-4e0c-bdbe-449d0e223353" />

***
Type “n” to create a new partition

select default and type "w"

<img width="450" height="122" alt="partition n" src="https://github.com/user-attachments/assets/948f1f89-fda9-4348-839c-90d7d203a96b" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/748fdbca-6f43-4ecc-bb45-9f94d490454e" />

<img width="522" height="148" alt="partition altereed" src="https://github.com/user-attachments/assets/57d6f886-82ae-4db0-a93b-c6e8e668f183" />

***
2.Create a Physical Volume

pvcreate /dev/sdb1

<img width="480" height="85" alt="pv create" src="https://github.com/user-attachments/assets/868dcc77-76cd-4b3d-95e5-9b97badc5fd2" />

To display the physical volume created,

pvdisplay /dev/sdb1

<img width="558" height="284" alt="pv display" src="https://github.com/user-attachments/assets/8c6f35ac-f54d-44ff-9fc2-77f67855c454" />

***
3.Create a Volume Group

- vgcreate vg_u01 /dev/sdb1

<img width="477" height="77" alt="vg created" src="https://github.com/user-attachments/assets/780cd80a-11e7-4783-824e-3aa4973b4c8c" />


- Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent

- vgdisplay vg_u01

<img width="589" height="429" alt="vg display vg1" src="https://github.com/user-attachments/assets/58aa6544-3e36-4516-af14-2bba72627fc2" />

***
4.Create a logical volume and map it to our volume group

- lvcreate -l 12799 -n lv_u01 vg_u01

<img width="527" height="69" alt="logical volume create" src="https://github.com/user-attachments/assets/e04cd20b-caa5-4343-9d00-a92358aa4956" />

- The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).
- to check the size of created lv run lsblk
- lsblk

<img width="535" height="240" alt="logical volume create u01" src="https://github.com/user-attachments/assets/21aa7668-0e66-40c4-8759-b96c0690db9f" />

-ls -l /dev/mapper/vg_u01-lv_u01

<img width="669" height="63" alt="logical volume create u01lslv" src="https://github.com/user-attachments/assets/aa411184-9dd1-4be3-b8c9-7916b54c824b" />

- Logical volume is created inside our volume group.

***
5.Format this logical volume using a file system

-  mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="666" height="200" alt="formatiing lv" src="https://github.com/user-attachments/assets/b328c598-b738-41ce-9925-95349df0a3eb" />

- Create a Directory and mount the logical volume “mkdir /u01” 
- and mount ext4 file system
- mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01
- mkdir /u01
- mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
<img width="660" height="311" alt="mkdir created" src="https://github.com/user-attachments/assets/6032d8e2-b4b7-4e93-914a-e698d844ae63" />

<img width="648" height="240" alt="df -f to see" src="https://github.com/user-attachments/assets/e5a44998-bbf8-4903-a555-3d0c42ccb8ca" />

Now we can see the logical volume is mounted.

***

6. Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.

- vi /etc/fstab

<img width="1031" height="531" alt="final" src="https://github.com/user-attachments/assets/61fc344a-2085-45eb-88b1-d52ee1346d57" />


***
<img width="1366" height="768" alt="last_step_block" src="https://github.com/user-attachments/assets/960bf075-6248-43db-b920-15b731400397" />


- Next, reboot the server and check if the mounted volume is there or not

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fc163c5b-1de1-40b5-8271-c2b126e295d9" />

- Then use df -h command again
<img width="639" height="392" alt="df -h last command" src="https://github.com/user-attachments/assets/ee70b64d-ffe6-42d7-8175-404cd2194b63" />



































































































































































