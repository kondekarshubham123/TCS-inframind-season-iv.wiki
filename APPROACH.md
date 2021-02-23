|Symbol            |   :o:     |:white_check_mark:|:heavy_check_mark:|
|------------------|-----------|------------------|------------------|
|Status            |Not Started|   In Progress    |Completed         |

|No |                                                         Task                                                                    |Status|
|--:|                                                         :--                                                                    | :--  |
| 1 |Collect the infra details from the user and Create CFT/ARM/Terraform Template through code. (e.g. Using files or any other means)|:heavy_check_mark:|
| 2 |Create CFT/ARM/Terraform Template which will create core constructs of public cloud AWS/Azure – VPC, SG, RT, LB, Apache-PHP & MySQL.|:heavy_check_mark:|
| 3 |A network with 2 subnets <p> - One public subnet i.e., internet facing subnet (instances launched in this subnet should be able to access the internet and the instances should be accessible from the internet over public IP address of the instance) <p>- One private subnet i.e. internal subnet (instances launched in this subnet should not be accessible from the internet). Consider necessary cloud network components in your solution to provide the appropriate access for the respective subnets.|                                                                 :heavy_check_mark:|
| 4 |Security Requirements – Traffic allowed to Apache-PHP only from LB, Traffic allowed to MySQL DB only allowed from Apache-PHP <br>(Respective Port Only)|                                                                                                                      :heavy_check_mark:|
| 5 |Once Servers are ready – both the servers Apache-PHP & MySQL need to be patched to latest version using Ansible                  |      :heavy_check_mark:|
| 6 |Configure the WordPress and configure the test blog and validate                                                                 |      :white_check_mark:|
| 7 |Create Autoscaling Group and add the Apache-PHP/ELB as target group setup minimum 1 nodes & maximum 3 nodes                      |:heavy_check_mark:|
| 8 |Configure the threshold so that in case CPU of Apache-PHP will increase > 70% it will add one more instance to handle the traffic|:heavy_check_mark:|
| 9 |Emulate the CPU utilization > 70%, additional Apache PHP should be added in LB                                                   |:heavy_check_mark:|
| 10|Once CPU utilization < 70%, no. of servers will be back to 1                                                                     |:heavy_check_mark:|