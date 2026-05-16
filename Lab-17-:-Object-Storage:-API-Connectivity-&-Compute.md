# Step 1 : Convert file in zip

- Login to server using puTTY and first create a directory scripts

- In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

- first we connect to putty then we create a folder named scripts and and under scripts directory we create a file random.txt

<img width="666" height="420" alt="objectstorage1" src="https://github.com/user-attachments/assets/2d8c9630-5cdd-4397-b5dd-b8c7dcb1869c" />

***
- Now we can move out of the scripts folder 

<img width="279" height="40" alt="objectstorage2" src="https://github.com/user-attachments/assets/e43f5b35-ae90-4c12-b9be-07fdf4395533" />

***
###  - In Object Storage we generally upload files not a folder , In windows we will create folder and keep some files in them , when we try to send this file we zip whole folder and then will attach to gmail and send this folder after converting to rar file

### -  So In Linux we do not use zip , Here we use tar process to convert a folder into a file and then we will try to transfer that file

### - We will change scripts folder to tar folder means will change it to zip folder 

- Here We created folder scripts and  then that folder is converted to tar file using command **tar -cvf scripts17052926 scripts**

<img width="590" height="184" alt="objectstoragetar3" src="https://github.com/user-attachments/assets/b609b5ee-bf7b-40e1-8912-6bf9dceeb4ff" />

***
- Now we will convert 3 more tar files 

**tar -cvf scripts18052926 scripts**

**tar -cvf scripts19052926 scripts**

**tar -cvf scripts20052926 scripts**

- Next we send tar files to bucket and the command to sent the file is a

**oci os object put -bn Test-bucket --file scripts07052026.tar**

- However, we can observe an error indicating that the OCI command is not found.

***
# Step 2: Download OCI CLI package

- 1.Run below command to download OCI cli package

sudo dnf install python3

<img width="1275" height="483" alt="python" src="https://github.com/user-attachments/assets/c1eac668-1d5a-41ee-9599-8ce9270a1d93" />

***

- 2 Install PIP (python package installer )

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3b99eabf-ce28-4c31-be44-de722c767706" />

- Press 'YES' to begin installation

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8a9604a1-123b-4313-bef3-e9fe651c40d9" />

***
# 3. Install OCI CLI using pip:

python3 -m pip install oci-cli --upgrade

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6d2b9473-3f27-45cb-ab24-b2faa55b3875" />

- The OCI cli package has been successfully downloaded.

***

- Verify the installation

oci --version

<img width="352" height="58" alt="version" src="https://github.com/user-attachments/assets/e9a8289d-5b44-4b6a-92b4-7713c9bbd4cb" />


- Again Run below command to send file in bucket

oci os object put -bn Test-bucket --file scripts07052026.tar

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/26a6e569-231d-43b1-b7e1-14a978e43703" />

***
Go to the userid and click on it

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/06dc1e2a-0039-4d81-a65d-89af30facd0e" />

- Then copy the OCID

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bdfe63ca-9d08-4c79-ba79-4c058853900d" />

***

Id : ocid1.user.oc1..aaaaaaaawdd7w7udkoethef2isombdnmnqlg5pxciry5l4cinextan7gz2la

- Paste it in the server

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1a10f5dd-c68e-43c5-b3bb-b8dc6e1e1243" />

***

- Next copy the tenancy OCID and paste it

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/568d35c3-b33e-4364-89b5-27dadcfceb88" />




























 































