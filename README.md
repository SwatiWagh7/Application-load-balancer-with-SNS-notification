# Application-load-balancer-with-SNS-notification
Here is the architecture Diagram of Project 
Create an Application Load Balancer with 3 target groups. Also integrate SNS with this if possible that means If instance is stop, if instance is not working then we will get email. In that we should get details like instance id , instance state, time etc Use IAM user for this task. 

<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/d4da9f11-205b-4370-bacd-7e05a0b5ec74" />
1. I have first created VPC and subnets with IAM user

2. Launched Three Instances with User Data script 
<img width="940" height="382" alt="image" src="https://github.com/user-attachments/assets/cf7adf99-131b-43aa-8923-e84639795c7a" />

##

3. After that Created Application Load Balancer with Three Target Gropus 

<img width="940" height="345" alt="image" src="https://github.com/user-attachments/assets/e40f6e45-b87a-402c-bfc8-4d915f21e5da" />

##

<img width="940" height="351" alt="image" src="https://github.com/user-attachments/assets/1b7dd550-da9e-4881-b8f4-dcc33a4ac7f4" />

##
4. Created SNS Topic for email notification 

<img width="940" height="427" alt="image" src="https://github.com/user-attachments/assets/2a8b2fe4-53dc-479d-b237-16efad0ecfcb" />

##
5. Also Created Lambda Function so that we will get proper format in the mail

<img width="940" height="434" alt="image" src="https://github.com/user-attachments/assets/e97e75f5-2e49-492e-a158-018b603cdc9e" />

##
6. Also Created Eventbridge rule so we can trigger instance state   

<img width="940" height="398" alt="image" src="https://github.com/user-attachments/assets/500c8483-d530-4b58-b52e-293b097b26b5" />

##
7. Final Output :

When instance is stop we will get email notification

<img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/bdcf4f38-9048-4c98-9940-163065af8159" />


