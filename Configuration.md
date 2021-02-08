# VPC Network and Firewall rule configuration

|VPC Network Configuration |Firewall rule configuration|
|--|--|
|<table> <tr><th> Key </th><th> Value </th></tr><tr><td> Name </td><td> mypronetwork </td></tr> <tr><td> Auto Create Subnetworks </td><td> True </td></tr> <tr><td>  Dynamic routing mode </td><td> Regional </td></tr> </table>| <table> <tr><th> Key1 </th><th> Value1 </th></tr><tr><td> Name </td><td> mypronetwork-allow-http-ssh-rdp-icmp </td></tr> <tr><td> Network </td><td> mypronetwork </td></tr> <tr><td> Source Ranges </td><td> 0.0.0.0/0 </td></tr> <tr><td> Allowed IP </td><td> TCP:[22,80,3389] ; ICMP </td></tr> <tr><th> Key2 </th><th> Value2 </th></tr><tr><td> Name </td><td> mypronetwork-wordpress-firewall-rule </td></tr> <tr><td> Network </td><td> mypronetwork </td></tr> <tr><td> Source Ranges </td><td> 0.0.0.0/0 </td></tr> <tr><td> Allowed IP </td><td> TCP:[80] </td></tr> <tr><td> Target Tags </td><td> wordpress </td></tr> </table>|

# Database configuration

|      Key      |     Value     |
| ------------- | ------------- |
| Instance ID   |   _InName_    |
| Root Password |   ****        |
|   Type        |   MySQL 5.7   |
|Instance connection name |NONE |
|Location       | NONE          |
|Connectivity   | :heavy_check_mark: Private IP and :heavy_check_mark: Public IP |
| Machine Type  | None          |
|Storage capacity| None |


# Instance template configuration

# Load Balancer configuration

# Stack driver configuration