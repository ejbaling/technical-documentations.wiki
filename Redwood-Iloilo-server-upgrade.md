## Create new instance from a snapshot
Service: AWS Lightsail

OS: Amazon Linux 2
```
Previous instance has 512 MB memory, 2 vCPUs Processing, 20 GB SSD Storage, 512 GB Transfer
Current instance has 1 GB memory, 2 vCPUs Processing, 40 GB SSD Storage, 1 TB Transfer
```
Configure the server using the steps below after creating an instance from a snapshot.

## Add DNS record
![Screenshot 2024-07-06 184250](https://github.com/ejbaling/technical-documentations/assets/3113782/9f75e756-c5d5-4a4f-a91c-a94f4b0158ea)

## Update Apache configuration files
Add the server alias `test.redwoodiloilo.com` in these files
* /etc/httpd/conf.d/vhost.conf
* /etc/httpd/conf.d/vhost-le-ssl.conf

Restart the web server
`
sudo systemctl restart httpd
`
Enable EPEL so that we can install Certbot
```
sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum-config-manager --enable epel
```
Install Certbot
```
sudo yum install certbot python2-certbot-apache -y

#Request and install SSL certificate
sudo certbot --apache
```
Access the new instance using the test address. If there are no issues then redirect the production domain to the new instance's static IP address. 

## Deploy server
### Using AWS CodeDeploy and AWS CodePipeline to Deploy Applications to Amazon Lightsail
https://aws.amazon.com/blogs/compute/using-aws-codedeploy-and-aws-codepipeline-to-deploy-applications-to-amazon-lightsail/

### Create an IAM user
Do not use the same user when registering Lightsail instance for CodeDeploy. Using the same user will fail.

### Create the S3 bucket
Create a new bucket. Do not use existing bucket.

### Create IAM Policy
User Policies
![Screenshot 2024-07-06 184250](https://github.com/ejbaling/technical-documentations/assets/3113782/6225e6c6-a15e-4b9f-b08b-0f2a664633d2)

### Register Lightsail instance with CodeDeploy
RUN ON YOUR LOCAL MACHINE!

Add the CodeDeploy user credentials on your local machine (C:\Users\<user>\.aws\credentials)
```
[default]
aws_access_key_id = <aws_access_key_id>
aws_secret_access_key = <aws_secret_access_key>
region = ap-southeast-2

[codedeploy]
aws_access_key_id = <aws_access_key_id>
aws_secret_access_key = <aws_secret_access_key>
region = ap-southeast-2
```
Register instance
```
aws deploy register-on-premises-instance --instance-name <instance-name> --iam-user-arn <iam-user-arn> --region ap-southeast-2 --profile codedeploy
```
Add tag to the instance. The tag will be used by CodeDeploy to know where to install your code. This must match the tag configured in CodeDeploy's Deployment Group.
```
aws deploy add-tags-to-on-premises-instances --instance-names <instance-name> --tags Key=Name,Value=<Must match the value in Deployment Group> --region ap-southeast-2 --profile codedeploy
```
List instances
```
aws deploy list-on-premises-instances --region ap-southeast-2 --profile codedeploy
```
To remove tags - you must update the user policy to include `codedeploy:RemoveTagsFromOnPremisesInstances`
```
aws deploy remove-tags-from-on-premises-instances --instance-names <instance-name> --tags Key=Name,Value=<Must match the value in Deployment Group> --region ap-southeast-2 --profile codedeploy
```
To de-register an instance - you must update the user policy to include `codedeploy:RemoveTagsFromOnPremisesInstances`
```
aws deploy deregister-on-premises-instance --instance-name <instance-name> --region ap-southeast-2 --profile codedeploy
```








 



