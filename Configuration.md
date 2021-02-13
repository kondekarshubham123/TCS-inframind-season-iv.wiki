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
|<table> <tr><th> Key </th><th> Value </th></tr><tr><td> Name </td><td> my-wordpress-template </td></tr> <tr><td> Zone </td><td> us-central1-a </td></tr> <tr><td>  machineType </td><td> e2-medium </td></tr> <tr><td>  network </td><td> mypronetwork </td></tr> <tr><td>  Boot Image </td><td> Debian-9 </td></tr>   <tr><td>  Startup Script </td><td> [Script](https://github.com/kondekarshubham123/TCS-inframind-season-iv/blob/main/dminfra/startup-script.sh) </td></tr> <tr><td>  Tags </td><td> wordpress </td></tr> </table>| <table> <tr><th> Key1 </th><th> Value1 </th></tr><tr><td> Name </td><td> None </td></tr> <tr><td> Network </td><td> None </td></tr> <tr><td> Source Ranges </td><td> None </td></tr> <tr><th> Key2 </th><th> Value2 </th></tr><tr><td> Name </td><td> None </td></tr> <tr><td> Network </td><td> None </td></tr> <tr><td> Source Ranges </td><td> None </td></tr> </table>|

# Load Balancer configuration

# Stack driver configuration