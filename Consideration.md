| Find a way to collect the infra details from the user and Create CFT/ARM/Terraform Template through code which will create core constructs of public cloud AWS/Azure VPC, SG, RT, LB, Apache-PHP & MySQL.                        |
| ----------------------------------------------------------------------------------- |

|**Automated Build**                                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------|
|Create AWS-CloudFormation/ARM Template to create core constructs required of public cloud i.e., VPC, SG, RT, LB, Apache-PHP & MySQL server|
|Update the both the servers with the latest patch/kernel version|
|Install & Configure Apache-PHP, MySQL|
|Configure test blog site|

|Self-Healing – Rightsizing - Autoscaling based on CPU utilization                |
|---------------------------------------------------------------------------------|
|Create Autoscaling Group for Apache-PHP servers and configure min=1, max=3 count.|
|Configure the Autoscaling scale-up policy based on below criteria                |

|Criteria                                             |
|-----------------------------------------------------|
|CPU > 70% - It will spin up EC2 Instance             |
|CPU < 70% - It will terminate additional EC2 Instance|