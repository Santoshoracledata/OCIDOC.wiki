# Connect to github Repo

##  Create New Repo  Name oci-terraform

* In configuration Choose Visibility Public 

* Add readme is ON

* Click on Create Repository 

<img width="1329" height="685" alt="1" src="https://github.com/user-attachments/assets/fad606cf-7d9e-4523-b408-ae87a4d3e8be" />

***

<img width="1339" height="671" alt="2" src="https://github.com/user-attachments/assets/a21653fe-3043-46d4-979b-5b61e2c06c41" />

***

##  Initiate git init code editor

       git init

<img width="857" height="253" alt="3" src="https://github.com/user-attachments/assets/3dee0724-5486-4681-a9d4-46aee32debff" />

***

Clone the git

             git clone  https://github.com/Santoshoracledata/oci-terraform.git


Here we clone our remote repo into the local folder

<img width="975" height="239" alt="4" src="https://github.com/user-attachments/assets/8bba0e17-400f-4052-8e0f-1eb4cff3cf93" />


***


## Add remote origin

      git remote add origin https://github.com/Santoshoracledata/oci-terraform.git

## Stage the git

     git add .


## Status check

    git status


***
## Commit


git commit -m "initial commit"

<img width="934" height="239" alt="5" src="https://github.com/user-attachments/assets/7d7fc138-3783-4ba0-a8f5-7c8360b11e44" />


When we run this command a error will come "Author identity unknown" to resolve this issue we will provide the user email id and user name details


          git config --global user.email "santoshtandale15@gmail.com"
          git config --global user.name "Santosh"

again run command

<img width="914" height="242" alt="6" src="https://github.com/user-attachments/assets/bf91cb22-f4a3-494a-a353-0ac0dfd2a432" />


***

## Push

