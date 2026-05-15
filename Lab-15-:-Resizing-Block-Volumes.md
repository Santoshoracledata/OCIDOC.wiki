# First Increase Size In Console
- Go to the Block Volumes, click on the 3 dots and select the edit option
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/651cd9dc-a8d9-4aee-b073-45bcf5d54113" />

***
- Then Update the size as 60GB and then click on update
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cb471431-970d-42fe-8557-3757a54fe6a7" />

***
- After clicking update, copy the given command

sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

<img width="849" height="575" alt="resizeblockvolumeinconsole" src="https://github.com/user-attachments/assets/f399884f-9349-41a3-9a60-55b7e5006b6b" />

***
# Now Increase the Disk Size
- Next, we will receive a rescan command that needs to be run in PuTTY to increase the size of the block volume.

- Before running this command, we will check the size of block volume


<img width="666" height="419" alt="lsblkresize" src="https://github.com/user-attachments/assets/d07f2fd3-9d25-464d-ab1e-2c78ae735845" />

***

- We also check the current size of the specific disk we want to increase
 
lsblk -ap /dev/sdb | head -2

<img width="715" height="421" alt="lsblkhead 2" src="https://github.com/user-attachments/assets/96f4546b-637d-43c7-bd83-a7d45731b67b" />

***

- Now, Edit the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)

sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1

echo "1" | sudo tee /sys/class/block/sdb/device/rescan

<img width="717" height="474" alt="lsecho1" src="https://github.com/user-attachments/assets/90b8c71a-3ab2-45af-b78d-3b94601a1fdd" />


***
- Then run lsblk command to check disk size has increased or not

<img width="718" height="473" alt="lsblksizeincrease" src="https://github.com/user-attachments/assets/6f95729a-d086-4393-a98c-9ee2178bdaa4" />

***
#  Verify whether the partition exists

- sudo parted /dev/sdb print

<img width="718" height="184" alt="sudopartition" src="https://github.com/user-attachments/assets/55de578d-2ff2-4126-9788-c1f2bd9615d5" />


***

Now Increase the partition to new size

sudo growpart /dev/sdb 1

<img width="727" height="473" alt="changepartition" src="https://github.com/user-attachments/assets/c9c97cfd-80b7-452c-8ced-1e15394567d0" />


***

Again run the partition command and check the size of part

<img width="709" height="179" alt="againrunpart" src="https://github.com/user-attachments/assets/d1a2887c-31ab-4f6f-ac93-9be834582f9d" />


***
Now size of the partition is increased

As we can see, the size has increased

<img width="713" height="464" alt="lsblkincreasesize" src="https://github.com/user-attachments/assets/2f46058d-ed25-4eaf-9cbd-1cf8146d20ba" />

***

Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)

lvdisplay -am /dev/mapper/vg_u01-lv_u01

<img width="727" height="501" alt="lsblkdevmap" src="https://github.com/user-attachments/assets/e30e4872-2a62-45d8-8b1b-8e3d94e9dd72" />

***
- The logical volume is still the same as before; it has not increased yet

- Now , Next we resize the Physical Volume

pvresize /dev/sdb1

pvdisplay /dev/sdb1

<img width="718" height="469" alt="pvrrsizedisplay" src="https://github.com/user-attachments/assets/46d9299b-3ba2-4e94-8a53-f98761f2e7fb" />


***
- Now check volume group allocated PE also

vgdisplay vg_u01

<img width="713" height="470" alt="vgdisplaychanged" src="https://github.com/user-attachments/assets/ab656660-0c58-4513-b2e0-2ed44877ebaa" />

***
- As we can see below, Logical volume is still not increased

<img width="715" height="469" alt="df -h new 123" src="https://github.com/user-attachments/assets/0305233a-6de1-4392-a46e-c2f15736daf2" />

<img width="716" height="471" alt="1lsblk" src="https://github.com/user-attachments/assets/302f5e25-c6c9-416c-9a25-559575ce3baf" />


***
Now, we Extend the Logical volume

 - lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

<img width="716" height="262" alt="lvextend" src="https://github.com/user-attachments/assets/9d22605a-4b3a-479d-9cae-8db2c41335a5" />

***
 - But df –h still shows the old value

<img width="648" height="240" alt="df -f to see" src="https://github.com/user-attachments/assets/fe034464-56c1-4dba-8ba2-b9b8b020212c" />

***
- Now The last step is to resize the file system to extended 10 gb with right file format

resize2fs /dev/mapper/vg_u01-lv_u01

<img width="713" height="116" alt="111" src="https://github.com/user-attachments/assets/e27e3a03-8aaf-41dd-856a-18c526301b81" />

***
- Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size

<img width="721" height="470" alt="1final" src="https://github.com/user-attachments/assets/1a9b6ffd-a4a8-447a-9a25-e4c825430174" />









































































































