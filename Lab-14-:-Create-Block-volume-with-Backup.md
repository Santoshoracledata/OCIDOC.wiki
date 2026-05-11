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
- Then write a a command lsblk - this command will shows volumes in your instance , here only one voule is showing sda 100 GB 
<img width="664" height="422" alt="commandpromptlsblk" src="https://github.com/user-attachments/assets/769b5286-2a0a-47f6-8e50-8c4368e9ce7b" />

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

-Then Again we run the command lsblk to see the attached boot volume of 50 GB 
<img width="672" height="421" alt="50gbattachedsda" src="https://github.com/user-attachments/assets/92f8db9b-1bfc-4076-849e-7462e9e60234" />

***
- Mounting Block Volumes for Immediate Use
            +---------------------------+
            |     Raw Block Device      |
            |   (/dev/sdb, /dev/nvme1)  |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     PV – Physical Volume  |
            |  (LVM metadata + PEs)     |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     VG – Volume Group     |
            |  (Storage pool of PVs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     LV – Logical Volume   |
            | (Flexible virtual disk)   |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |   Filesystem (ext4/xfs)   |
            | (Organizes files/dirs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |        Mount Point        |
            |   (/data, /mnt/backup)    |
            +---------------------------+

***

- Then run command df -h which shows newly created boot volume is not attached (Here this shows particular volume is not mounted to the instance)
<img width="663" height="417" alt="df-h" src="https://github.com/user-attachments/assets/aefc5ab2-5ea7-4981-bcd7-083cbf2a20c3" />

***
- Then for mounting purpose we first format the disk by sing the command fdisk /dev/sdb(sdb is a block volume name created in putty ) then after that command enter M to get help 
<img width="662" height="429" alt="help -m" src="https://github.com/user-attachments/assets/8a2a9c7d-55df-42db-a24f-1ab4766510f4" />

***
- Now we are going to create partition by using the command n we  go with the primary partition p and partition number default 1 and sector default as 2048
<img width="665" height="422" alt="2048" src="https://github.com/user-attachments/assets/2c382bcc-1561-4626-8965-7422bda7b949" />

***
- created a new partition of type linux and of size 50GB then we  write w command to write to partition
Now we are going to create physical volume with the command "pvcreate /dev / sdb1"
<img width="662" height="426" alt="pvcreated" src="https://github.com/user-attachments/assets/46a490d1-1f76-4f3e-9adb-c3530dbe2f70" />

***
- Now we can check Physical Volume is created or not using command "pvdisplay/dev/sdb1"
<img width="663" height="423" alt="pvdisplay" src="https://github.com/user-attachments/assets/8139901f-1d5b-4a2b-b0cc-7fb7e4bc5a0c" />

***
- Now we have to create Volume Group using command " vgcreate vg_u01 /dev/sdb1" , and created volume group can be seen using "vgdisplay vg_u01 /dev/sdb1"
<img width="748" height="470" alt="vgcreatedsiplay" src="https://github.com/user-attachments/assets/808e2924-938f-4dfa-bca4-73b5143723f7" />

***
- Next we will create logical volume using the command "lvcreate -1 12799 -n lv_u01 vg_u01"
<img width="536" height="289" alt="lvcreated" src="https://github.com/user-attachments/assets/9ff187f3-3dff-47c2-b2ed-d12d6b4bc1b2" />

***
- Logical volume is created inside our volume group. using the command "ls -l /dev/mapper/vg_u01-lv_u01"
<img width="624" height="216" alt="devmaper" src="https://github.com/user-attachments/assets/1f1d99b1-4096-466a-aaab-85eb4dd13c46" />
***
- Format this logical volume using a file system usingn command "mkfs.ext4 /dev/mapper/vg_u01-lv_u01"
<img width="634" height="283" alt="laststep" src="https://github.com/user-attachments/assets/257cf104-1502-457b-be73-28209d1033d0" />

***
- Create a Directory and mount the logical volume “mkdir /u01” and mount and mount ext4 file system






















































































































