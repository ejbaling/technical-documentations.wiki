### 1. Apply pending updates
`$ sudo yum update`
### 2. Search for Docker package
`$ sudo yum search docker`
### 3. Get version information
`$ sudo yum info docker`
### 4. Install docker
`$ sudo yum install docker`

Note: Docker was never installed in Redwood Iloilo server since both the existing website and the planned Woo Commerce website will use the same port 443. 

Reference: https://www.cyberciti.biz/faq/how-to-install-docker-on-amazon-linux-2/

### 5. Start docker (Only if it is not already running)
`$ sudo service docker start`