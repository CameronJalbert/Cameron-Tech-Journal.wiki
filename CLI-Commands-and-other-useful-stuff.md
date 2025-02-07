# Example below but use it. 

* RSA KEY: dorm
* SG: CamClass_SG
* AMI LINUX: (ami-085ad6ae776d8f09c)
* AMI WINDOWS: (ami-04f77c9cd94746b09)

## COMMANDS 

* Linux ```“aws ec2 run-instances --image-id ami-085ad6ae776d8f09c --count 1 --instance-type t2.micro --key-name dorm --security-groups CamClass_SG --region us-east-1”```

* Windows ```“aws ec2 run-instances --image-id ami-04f77c9cd94746b09 --count 1 --instance-type t2.micro --key-name dorm --security-groups CamClass_SG --region us-east-1”```

### SSH into these machines 

* In order for this to work. You need to make sure your security group on the website allows your ip or all ip traffic in order to ssh. 
* You also need to list the source directory/full path of the rsa key “.pem”. 
* You also need to know the default user of the machine you are connecting to or a user that is made. 
* You also need the dns of the machine which can be found with the command (aws ec2 describe-instances) 


# Connecting to Windows VIA RDP 
* First you need to allow RDP in your security groups rules so that you can connect
![image](https://github.com/user-attachments/assets/7d838ed5-e0e5-492a-a7cc-1e595898dbb8)

* Then Decrypt the password of the rsa key used to launch the instance to begin with. In my case it is Dorm.pem.
![image](https://github.com/user-attachments/assets/5e8bd5d7-35a7-450d-bb51-bc8e21ff8946)

*Finally Download the rdp File so that you can remote desktop into the ec2. 
 
![image](https://github.com/user-attachments/assets/18700efd-a7f1-45d5-8a9e-650da45afb3e)

![image](https://github.com/user-attachments/assets/2ce6c46a-6d0e-4d52-b9d6-1c4b2d26c287)

Be sure to also have your public DNS on hand as well as the decrypted password so that you can enter. 
The default user for this machine *Should* be ec2-user


### WORK IN PROGRESS FOR LATER 

![image](https://github.com/user-attachments/assets/6bef47bf-57e4-4184-86f8-83b7f9eda825)
![image](https://github.com/user-attachments/assets/6ed7c3a1-2e44-4ad8-8f48-b112471a5c78)

![image](https://github.com/user-attachments/assets/8b4f70e5-ffc3-4246-87c8-280fbd2c25f9)
![image](https://github.com/user-attachments/assets/d07ec802-0c5b-4671-8041-0fa38bc8ab79)

![image](https://github.com/user-attachments/assets/4c1c85f4-c0d8-409f-8e13-be00e3477a35)
![image](https://github.com/user-attachments/assets/8024f263-27e0-427b-94a1-877d0f731904)


