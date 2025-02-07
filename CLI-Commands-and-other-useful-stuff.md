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