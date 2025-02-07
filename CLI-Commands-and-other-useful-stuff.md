# Example below but use it. 

* RSA KEY: dorm
* SG: CamClass_SG
* AMI LINUX: (ami-085ad6ae776d8f09c)
* AMI WINDOWS: (ami-04f77c9cd94746b09)

## COMMANDS 

* Linux ```“aws ec2 run-instances --image-id ami-085ad6ae776d8f09c --count 1 --instance-type t2.micro --key-name dorm --security-groups CamClass_SG --region us-east-1”```

* Windows ```“aws ec2 run-instances --image-id ami-04f77c9cd94746b09 --count 1 --instance-type t2.micro --key-name dorm --security-groups CamClass_SG --region us-east-1”```
