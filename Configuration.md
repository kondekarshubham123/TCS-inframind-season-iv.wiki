# VPC Network and Firewall rule configuration

|VPC Network Configuration |Firewall rule configuration|
|--|--|
|<table> <tr><th> Key </th><th> Value </th></tr><tr><td> Name </td><td> mypronetwork </td></tr> <tr><td> Auto Create Subnetworks </td><td> True </td></tr> <tr><td>  Dynamic routing mode </td><td> Regional </td></tr> </table>| <table> <tr><th> Key1 </th><th> Value1 </th></tr><tr><td> Name </td><td> mypronetwork-allow-http-ssh-rdp-icmp </td></tr> <tr><td> Network </td><td> mypronetwork </td></tr> <tr><td> Source Ranges </td><td> 0.0.0.0/0 </td></tr> <tr><td> Allowed IP </td><td> TCP:[22,80,3389] ; ICMP </td></tr> <tr><th> Key2 </th><th> Value2 </th></tr><tr><td> Name </td><td> mypronetwork-wordpress-firewall-rule </td></tr> <tr><td> Network </td><td> mypronetwork </td></tr> <tr><td> Source Ranges </td><td> 0.0.0.0/0 </td></tr> <tr><td> Allowed IP </td><td> TCP:[80] </td></tr> <tr><td> Target Tags </td><td> wordpress </td></tr> </table>|

# Database configuration

|      Key      |     Value     |
| ------------- | ------------- |
| Instance ID   |master-instance-{Random suffix}  |
| Root Password |   changeme    |
|   Type        |   MySQL 5.7   |
|region         | us-central1   |
|Network name   | mypronetwork  |
|Connectivity   | :heavy_check_mark: Private IP and :heavy_check_mark: Public IP |
| Machine Type  | db-n1-standard-1 (1-vcpu ,3.7GB Memory)         |
|Storage capacity| 10GB |
|Deletion Protection|:heavy_check_mark: | 


# Instance template and Instance groups configuration
|Instance template Configuration |Instance groups configuration|
|--|--|
|<table> <tr><th> Key </th><th> Value </th></tr><tr><td> Name </td><td> my-wordpress-template </td></tr> <tr><td> Zone </td><td> us-central1-a </td></tr> <tr><td>  machineType </td><td> e2-medium </td></tr> <tr><td>  network </td><td> mypronetwork </td></tr> <tr><td>  Boot Image </td><td> Debian-9 </td></tr>   <tr><td>  Startup Script </td><td> [Script](https://github.com/kondekarshubham123/TCS-inframind-season-iv/blob/main/dminfra/startup-script.sh) </td></tr> <tr><td>  Tags </td><td> wordpress </td></tr> </table>| <table> <tr><th> Key1 </th><th> Value1 </th></tr><tr><td> Name </td><td> my-wordpress-template-us-igm </td></tr> <tr><td> Instance Template </td><td> my-wordpress-template </td></tr> <tr><td> Min Replicas </td><td> 1 </td></tr> <tr><td> Max Replicas </td><td> 3 </td></tr> <tr><td> Condition </td><td> CPU utilization 70% </td></tr></table>|

# Load Balancer configuration
|      Key      |     Value     |
| ------------- | ------------- |
| Type   |HTTP(S) Load Balancing|
| Internet facing |From Internet to my VMs |
|Name| mylbhandler |
|Backend Service| Instance Group: my-wordpress-template-us-igm <p> Balencing Mode : Utilization<p>Maximum RPM: 70%|
|Front-End configuration|Protocol: HTTP <p>IP version: IPV4 <p>IP Address: Ephemeral|

# Stack driver configuration
|      Key      |     Value     |
| ------------- | ------------- |
| Resource Type | VM Instance   |
| Metric        |CPU Usage      |
| Period        | 1-minute      |
