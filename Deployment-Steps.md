### Common for both
At first, you need to clone my repository on google cloud platform.

for that, [Login](https://console.cloud.google.com/) to your **gcp account** and perform following steps.

Step 1. In the Cloud Console, in the top right toolbar, click the **Activate Cloud Shell** button. and make sure you open the right project.

Step 2. Clone my repo. by running following command on cloud shell.

```markdown
git clone https://github.com/kondekarshubham123/TCS-inframind-season-iv.git
```

these are common steps for both,either you deploy your app using deployment manager or terraform

--- 

# Using Deployment Manager

:pushpin: Make sure you did performed above [steps](https://github.com/kondekarshubham123/TCS-inframind-season-iv/wiki/Deployment-Steps#common-for-both)

Step 3. Change your current directory to `dminfra` 


```markdown
cd ~/TCS-inframind-season-iv/dminfra
```

Step 4. Preview your Deployment

Give name to your deployment by replacing [Deployment_Name] variable with any name and [config.yaml] with configuration file.

```markdown
gcloud deployment-manager deployments create [Deployment_Name] --config=[config.yaml] --preview
```

Step 5. Finally deploy your app

```markdown
gcloud deployment-manager deployments update [Deployment_Name]
```

and :sparkles: **congratulations** :sparkles: you have successfully deployed high availability wordpress app using deployment manager.

---

:wastebasket:
**Optional** step for deleting your deployment you can run following command on cloud shell.

```markdown
gcloud deployment-manager deployments delete [Deployment_Name]
```
---

# Using Terraform

:pushpin: Make sure you did performed above [steps](https://github.com/kondekarshubham123/TCS-inframind-season-iv/wiki/Deployment-Steps#common-for-both)

Step 3. Change your current directory to `tfinfra` 


```markdown
cd ~/TCS-inframind-season-iv/tfinfra
```

Step 4. Preview all the directory and check configurations

```markdown
terraform init
terraform validate
```

Step 5. show changes for current configurations and finally deploy your app

```markdown
terraform plan
terraform apply
```
type `yes` to accept all the configurations.

and :sparkles: **congratulations** :sparkles: you have successfully deployed high availability wordpress app using terraform.

---

:wastebasket:
**Optional** step for deleting your deployment you can run following command on cloud shell.

```markdown
terraform destroy
```
---

SO this is all about deployement.