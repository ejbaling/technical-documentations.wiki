## Create new instance from a snapshot
Service: AWS Lightsail

OS: Amazon Linux 2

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


 



