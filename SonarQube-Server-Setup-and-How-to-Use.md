Reference: https://www.youtube.com/watch?v=AYl3A3ac7bg&ab_channel=DevOpsCoach

* Proxmox VM: 100 (ubuntu-server)
* OS: ubuntu-24.0lts
* Docker version 27.3.1, build ce12230

## Pre-requisite

## Install from Docker image
https://docs.sonarsource.com/sonarqube/latest/setup-and-upgrade/install-the-server/installing-sonarqube-from-docker/

Create the volumes with the following commands: 
```
emmanuel@ubuntu-server:~/sonarqube$ sudo docker volume create --name sonarqube_data
emmanuel@ubuntu-server:~/sonarqube$ sudo docker volume create --name sonarqube_logs
emmanuel@ubuntu-server:~/sonarqube$ sudo docker volume create --name sonarqube_extensions
```

Create sonarqube directory and create sonarqube.yaml
```
emmanuel@ubuntu-server:~/sonarqube$ touch docker-compose.yaml
emmanuel@ubuntu-server:~/sonarqube$ ls -l
total 4
-rw-rw-r-- 1 emmanuel emmanuel 229 Oct 27 07:51 docker-compose.yaml
emmanuel@ubuntu-server:~/sonarqube$
```
Content copied from the link
```
services:
  sonarqube:
    image: sonarqube:community
    hostname: sonarqube
    container_name: sonarqube
    read_only: true
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: <your-password>
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
      - sonarqube_temp:/opt/sonarqube/temp
    ports:
      - "9000:9000"
  db:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s
      timeout: 5s
      retries: 5
    hostname: postgresql
    container_name: postgresql
    restart: unless-stopped
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: <your-password>
      POSTGRES_DB: sonar
    volumes:
      - postgresql:/var/lib/postgresql
      - postgresql_data:/var/lib/postgresql/data

volumes:
  sonarqube_data:
  sonarqube_temp:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql:
  postgresql_data:
```

Start the container by using Docker compose
```
sudo docker compose up -d
```

If you are getting "FATAL: role "root" does not exist." Replace the line
```
test: ["CMD-SHELL", "pg_isready"]
```
with the solution from this page https://github.com/peter-evans/docker-compose-healthcheck/issues/16
```
test: ["CMD-SHELL", "pg_isready -d sonar -U sonar"]
```

[Elasticsearch: Max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]](https://stackoverflow.com/questions/51445846/elasticsearch-max-virtual-memory-areas-vm-max-map-count-65530-is-too-low-inc)

Update /etc/sysctl.conf by adding
vm.max_map_count = 262144

Also run
```
sysctl -w vm.max_map_count=262144
systemctl restart docker
```
## Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

Log in to start using Tailscale by running: sudo tailscale up

## Setup Tailscale Funnel
Run sudo tailscale funnel --bg 80 to expose the web server publicly. Access the website using the tailnet domain (e.g. https://sonarqube.your-server.ts.net). The server can be a virtual machine running on Proxmox.

To disable the proxy, run: sudo tailscale funnel -https=443 off

## Run analysis on your project
1. Login to you SonarQube server https://sonarqube.your-server.ts.net. On you first login, use the default username admin and password admin.
2. Create a new project. You will assign this project's name when you run the scanner.
3. Setup the Analysis Method. 
   * Select Analysis Method: Locally.
   * Download the Scanner for Windows. 
   * Extract the file. 
   * In the folder created, go inside the conf folder. 
   * Update the line to point to the SonarQube server URL.
     ```
     sonar.host.url=https://sonarqube.your-server.ts.net
     ```
   * Take note of the command for running the analysis.
4. Launch a Windows command prompt. Set your current directory to the extracted zip file's bin folder.
5. Run the SonarQube analysis command from step 3
```
.\sonar-scanner.bat -D"sonar.projectKey=local-test-project" -D"sonar.sources=.\laundryapp\." -D"sonar.host.url=https://sonarqube.your-server.ts.net" -D"sonar.token=sqp_9bd66c58d57767a3649ccacbd51bee58eb04d4fc"
```

## Nodejs Code Evaluation Using Jest (This is what is currently used in most of my projects (e.g. react-api)
Reference: https://medium.com/swlh/nodejs-code-evaluation-using-jest-sonarqube-and-docker-f6b41b2c319d

Install Jest on your existing Nodejs project.
```
npm install -save jest
```  

Install sonarqube-scanner, jest-sonar-reporter
* sonarqube-scanner is necessary to scan JS code very simply, without needing to install any specific tool or (Java) runtime. - https://www.npmjs.com/package/sonarqube-scanner
* jest-sonar-reporter is a custom results processor for Jest. The processor converts Jest’s output into Sonar’s [generic test data](https://docs.sonarqube.org/display/SONAR/Generic+Test+Data) format.
```
npm install -D sonarqube-scanner jest-sonar-reporter
```

Add sonar-project.js to the project's root folder
```
const SonarqubeScanner = require("sonarqube-scanner").default;
const sonarqubeScanner = SonarqubeScanner(
  {
    serverUrl: "https://sonarqube.your-server.ts.net",
    token: "your-token",
    options: {
      "sonar.sources": "src",
      "sonar.tests": "test",
      "sonar.inclusions": "**", // Entry point of your code
      "sonar.test.inclusions":
        "src/**/*.spec.js,src/**/*.spec.jsx,src/**/*.test.js,src/**/*.test.jsx",
      "sonar.javascript.lcov.reportPaths": "coverage/lcov.info",
      "sonar.testExecutionReportPaths": "coverage/test-reporter.xml",
      "sonar.projectName": "laundryapp",
      "sonar.projectDescription": 'Description for "react-api" project...',
      "sonar.projectKey": "laundryapp",
    },
  },
  () => {}
);

module.exports = sonarqubeScanner;
```

Create directory and file src/test/index.test.js
```
test("string with a single number should result in the number itself", () => {
  expect(1).toBe(1);
});
```
Run
```
npm run test
npm run sonar
```

## Configure SonarQube for a .NET Core application, along with Unit Tests
https://medium.com/@fradkilo700/configure-sonarqube-for-a-net-core-application-along-with-unit-tests-311bf115a251



