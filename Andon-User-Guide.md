![Andon Logo](https://github.com/tieto-andon/andon/blob/master/pics/Andon_logo.PNG)

# Andon User Guide

## Andon overview
Andon is a Continuous Delivery (CD) platform and boilerplate which uses Docker container-based testing environments with multiple different resources and tools. To achieve this, Andon utilizes GoCD, Docker containers, Robot Framewrk, tools and services, like e.g. Service Virtualization. Also, OWASP ZAP, Selenium grid, SonarQube and HP Fortify can be utilized. The main benefit is to get all of these services deployed as a part of your CD pipe as easily as possible using Continuous Delivery as a Code (CDaaC) principle. 
Following image is an overview of how the system works. You can also utilize static GoCD agents to run static payloads on normal VMs as a part of GoCD pipeline. 
The main point is to have all defined (code, tests, cd pipe configuration, deployment scripts) in the source code which GoCD then executes when it detects a change in your SCM system. With this approach, you can have your Continuous Delivery value stream scaling to your testing and other needs through code. 

![Andon Overview](https://github.com/tieto-andon/andon/blob/master/pics/andon_overview.png)
Andon Architectural Overview

## Abbreviations
* CD	Continuous Delivery
* E2E	End to End
* GIT	Version control system
* GitHub 	Version control system and internet hosting service
* SCM	Software Configuration Management
* SV	Service Virtualization

## Prerequisites for Andon
### Environment requirements
* Ubuntu 16.04 <br>
* CentOS 7 <br>
* Docker 1.13 <br>
* Docker Compose 1.10 <br>

### SW Project requirements
A minimum requirement for your project is to have something compilable and/or testable in version control system. It is possible to install the build and test tools on the fly to the environments and there are a couple of predefined supported compiling environments available (Table 1). Then you add a minimum <project_name>.andon.yml file to your root folder in your version control system.

To fully utilize Andon possibilities, like for e.g. create test environments on Andon host you need to have Docker image and Docker Compose files created for the system under test (SUT) components. 
*.andon.yml files can be also defined for integration and E2E acceptance testing. These files need to be located in your project's SCM source code tree. Please review Andon demo application for examples (https://github.com/tieto-devops-demos). *NOTE* Your projects must be using GIT as a version control system.

If you use CA Service Virtualization (SV) you need to have an SV MARI file of your recordings added to the SCM project tree where you want to use them. The instructions for recording existing interfaces are in the [SV User Guide](https://docops.ca.com/devtest-solutions/8-0/en/using/using-ca-service-virtualization).

### List of supported compiling environments

| Agent   | Build automation tool and version  | Docker image name  | go_cd_agent_props in Andon.yml |
|---|---|---|---|
| Java 7 | maven3  |  andon/andon-gocd-agent-java7-maven3   | java:7 <br> maven  |
| Java 8 | maven3  |  andon/andon-gocd-agent-java8-maven3   | java:8 <br> maven |
| NodeJS 4 | npm4 | andon/andon-gocd-agent-node4  | node:4 <br> npm:4 |
| NodeJS 5 | npm4 | andon/andon-gocd-agent-node5  | node:5 <br> npm:4 |
| NodeJS 6 | npm4 | andon/andon-gocd-agent-node6  | node:6 <br> npm:4 |
| Clojure | Leiningen  | andon/andon-gocd-agent-java8-clojure-leiningen  | java: 8 <br> clojure <br> leiningen  |
| Ansible | Ansible  |  andon/andon-gocd-agent-ansible | java:8 <br> ansible |
| Robot Framework  | Python 2.7  | andon/andon-gocd-agent-python2.7-robot  | robot_framework: true  |
| Python  | Python 2.7  | andon/andon-gocd-agent-python2.7 | python: 2.7  |
| Python  | Python 3.5  | andon/andon-gocd-agent-python3.5 | python: 3.5  |

Table 1: List of supported compiling environments

### Minimum/recommended requirements
|   | Minimum | Recommended |
|---|---------|-------------|
| vCPU | 2 x vCPU | 8 x vCPU |
| Memory | 8 GB RAM | 24 GB RAM |
| Disk | 70 GB | 500 GB |

Table 2: Minimum/recommended requirements

## Installation
You can deploy Andon from Tieto DevOps Space or by contacting Andon-users for an on-site installation on our public slack-channel. 

•	[Tieto DevOps Space Installation](http://tds.tieto.com/) <br>
•	[On-Site installation](https://join.slack.com/t/andon-tieto/shared_invite/enQtMzQ3MTI1MzU3MTUyLWI4YjNiZDdiOGI4MmY5OWU1ZDE2ZTg5MjM0Y2Q4MWU0MDM5YTMxYTA2N2Y3MTNiODI4MTBkOTdiZTk4OWNhMDM)

## Setup

1. Open Andon Engine url (https://\<hostname\>) in browser and accept possible self signed certificates.

  ![Andon Engine UI](https://github.com/tieto-andon/andon/blob/master/pics/Andon_repos.png)
  Andon Engine UI

  - (FOR NOW) You need to be login to our public Docker repository to be able yo use our GoCD Elasti plugins. We are on a procudeure on open sourcing these but in the mean time please contact our Slack channel to login to our public Docker Artifactory.  

  - Add **Add Configuration Repository**

  - Fill in username/password and project URL in HTTP format and branch where you have *.andon.yml files defined (See further how to create those in your own software project).

  Image: Andon Add configuration repo

  ![Andon Add Repo](https://github.com/tieto-andon/andon/blob/master/pics/Andon_add_repo.png)

  - Click **Add**

2. Select **Settings** and **Variables**

  - Fill in needed Environment value name(s) and value(s). If you want the value to be hidden in runtime and in UI, please select "Hidden" check box to encrypt the value.

  ![Andon Engine UI Environment values](https://github.com/tieto-andon/andon/blob/master/pics/Andon_variables.png)

  Image 3: Andon Engine UI Environment values

  - Select **Add** to fill in created environment value name and value.

  - Select **SSH keys** tab to fill in SSH private key name and key. Once SSH key has been uploaded, it can be used in the scripts from directory /etc/andon/ssh_keys when running the jobs in GoCD

  ![GoCD credentials and Agent versions](https://github.com/tieto-andon/andon/blob/master/pics/Andon_services.png)
  Image: Andon addtional services

  - Select **Add Service** to add more 3rd party services to be accessed when running GoCD jobs. For example, there is SonarQube predefined for you to utilize using docker-compose format. 

3. Select GoCD Pipelines to open GoCD

  - Pipelines are created and you can see all projects that were defined earlier. More information from [GoCD user guide](https://github.com/gocd/docs.go.cd) 

  ![Example of project pipelines view in GoCD.](https://github.com/tieto-andon/andon/blob/master/pics/gocd.png)

  Image 5: Example of project pipelines view in GoCD.

  - Each projects can be explored by selecting links inside of the project block.

  ![Example of the project pipeline in GoCD](https://github.com/tieto-andon/andon/blob/master/pics/catalog_master.png)

  Image 6: Example of the project pipeline in GoCD.

## *.andon.yml parameters
<service>.andon.yml is the configuration file for Andon Engine, which is a fork from GoCD Elastic Plugin (https://github.com/gocd-contrib/docker-elastic-agents) and gocd-yaml-config-plugin (https://github.com/tomzo/gocd-yaml-config-plugin). 

*Only* part we have added to the YML part is the "andon" section under *job* YML parser configuration. See example projects for example in https://github.com/tieto-devops-demos

Every project needs to have its own <service>.andon.yml-file which should be placed in the projects in the projects root directory. You can have multiple *.andon.yml files in one repository. There is usually one different GIT repository for all of the pipelines.  

### General
General is optional, common pipeline properties which are defined for whole project.
```yml
general:
  whitelist: 	
    true # pipeline is started if project code is changed 
    false # pipeline is started if any code is changed in the same repository
  pipeline_base_name: 
    my_project # it is used in pipeline, name is fetched from pom.xml, but if it is defined here separately, this is used in pipeline.
  dependency:
    # Project (pipeline) name and its stage. Note, if project name is changed in pipeline_base_name, that will be used.
    - Pipeline X [Stage X]
```
### Pre-stage
Pre-stage is optional and is executed before any other stages. This may be useful when deploying test environments somewhere else or resetting test data on test databases.
```yml
pre_stage:
  go_cd_agent_props:  # defines in which go_cd_agent commands are executed
  custom_cmd:  # defines which commands are executed in agent. 
```
### Compile
If no artifacts defined default artifacts are: build target/\*.jar, test target/surefire-reports/\*
```yml
compile:
  go_cd_agent_props:  # defines in which go_cd_agent commands are executed
  sonarqube: 
    true # Defines that SonarQube is used.
    false # Defines that SonarQube is not used.
  stages:  # Defines ordered stages which are executed in compile-phase.
    - stage: # Defines build unique name
      jobs: # Defines which jobs are executed in stage.
        - job: # Defines jobs unique name
          artifacts: #optional
            test:
              source: # a file or folder to publish to server (** means any path, * means any file or folder name)
              destination: # destination directory relative to artifacts folder
            build:
              source: # a file or folder to publish to server (** means any path, * means any file or folder name)
              destination: # destination directory relative to artifacts folder
   	  tasks: # Defines ordered list of tasks to execute in defined job.
            - task: # Defines which tasks are executed. There can be several tasks under one task.
```
### Testing
```yml
testing: 
  compose_file_path: # Defines the path for the docker-file
  compose_file_names: # Defines the file name of the docker-file(s)
  service_virtualization: # Defines if service virtualization is used. If this is not defined, SV is not used.
    mari_file_path: # Defines the path for the mari-file
    mari_file_names: # Defines the names for the mari-file(s)
  tests: # Defines the test phases
    go_cd_agent_props: # Defines which agent is used
    test_services: # Defines which services are on. Supported services are service_virtualization, robot_framework, cucumber. Services which has true value, are generating tab to job results (except: SV).
    stages: # Defines ordered stages which are executed in this phase. 
      - stage: # Defines build unique name
        jobs: # Defines which jobs are executed in stage.
          - job: # Defines jobs unique name
            artifacts: #optional
              test:
                source: # a file or folder to publish to server (** means any path, * means any file or folder name)
                destination: # destination directory relative to artifacts folder
              build:
                source: # a file or folder to publish to server (** means any path, * means any file or folder name)
                destination: # destination directory relative to artifacts folder
            tasks: # Defines ordered list of tasks to execute in defined job.
              - task: # Defines which tasks are executed. There can be several tasks under one task. 
                build_path:
                run_if_conditions: # Defines when next command is executed.
                  passed # Command is executed if previous command was passed
                  failed # Command is executed if previous command was failed
                  any # Command is executed no matter what was the previous command status
            browser_stack:
              true # Defines that Browser Stack is in use
              false # Defines that Browser Stack is not in use
            owasp_zap:
              true # Defines that owasp_zap is in use
              false # Defines that owasp_zap is not in use
            selenium_grid:
              true # Defines that selenium_grid is in use
              false # Defines that selenium_grid is not in use
  selenium:  # Defines which version of selenium is used, which browsers are used and how many instances (scale) are generated
    version: "<version number>" / “latest”
    browsers:
      - name: chrome/firefox
        amount:
  cron_timer:  # Schedules the job to be executed when desired.
```
### Production
```yml
trigger_mode: manual # Define only if next job can not be triggered automatically, by default it is automatic
go_cd_agent_props:  # Defines in which go_cd_agent commands are executed
stages:  # Defines ordered stages which are executed in compile-phase.
  - stage: # Defines build unique name
    jobs: # Defines which jobs are executed in stage.
      - job: # Defines jobs unique name
        artifacts: #optional
          test:
            source: # a file or folder to publish to server (** means any path, * means any file or folder name)
              destination: # destination directory relative to artifacts folder
          build:
            source: # a file or folder to publish to server (** means any path, * means any file or folder name)
            destination: # destination directory relative to artifacts folder
   	tasks: # Defines ordered list of tasks to execute in defined job.
          - task: # Defines which tasks are executed. There can be several tasks under one task
```
### Post stage
```yml
post_stage:  
  go_cd_agent_props: # Defines in which go_cd_agent commands are executed
  custom_cmd: # Defines which commands are executed in agent. Note, that syntax must be checked from agent.
```
## Template
[Andon.yml template](https://github.com/tieto-andon/andon/blob/master/andon-template.yml)
## Materials
Demo application is available in [GitHub](https://github.com/tieto-devops-demos) (forked from [microservice](https://github.com/ewolff/microservice))
You can fork the demo and modify it for your project own usage. Remember to update url’s accordingly.

## Continuous Delivery tools in Andon
### GoCD
GoCD can be accessed from Andon host on port 8080 – configured pipelines, logs and reports (OWASP ZAP, Robot Framework and Cucumber) can be found there. More information about [GoCD](https://www.go.cd/).

### Selenium Grid
Selenium Grid can be accessed only via maven container during test execution (http://hub:4444/wd/hub). More information about [Selenium Grid](https://github.com/SeleniumHQ/selenium/wiki/Grid2).
Selenium Grid address is given as an argument in the Robot Framework’s Selenium2Library OpenBrowser –keyword (REMOTE_URL –variable):
```RobotFramework
*** Keywords ***
Open Browser And Navigate to Main Page
  [Documentation]
  Set Selenium Speed  5 seconds
  ${remote}=  Get Variable Value  ${REMOTE_URL}  None
  Open Browser  ${URL}  ${BROWSER}  None  ${REMOTE_URL}  ${DESIRED_CAPABILITIES}  None
  Maximize Browser Window
```
### OWASP ZAP
OWASP ZAP can be accessed from Andon host on port 8000. Its report can be found from GoCD. More information about [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)
You need to run OWASP ZAP as a proxy, so e.g. using Selenium2Library in Robot Framework you have to configure the browser proxy settings in DesiredCapabilities variable in the OpenBrowser -keyword (below example is for Chrome browser): 
```
{"acceptSslCerts":"true","proxy":{"proxyType":"manual","httpProxy":"${robot.http_proxy_host}:${robot.http_proxy_port}"}}
```
[OWASP ZAP](https://github.com/pdsoftplan/zap-maven-plugin) is used through Maven plugin in the acceptance-test project. 

Below is an example Maven plugin configuration for the OWASP ZAP:

```Maven
<build>
        <plugins>
            <plugin>
                <groupId>br.com.softplan.security.zap</groupId>
                <artifactId>zap-maven-plugin</artifactId>
                <version>1.2.1-0</version>
                <configuration>
                    <targetUrl>${robot.frontend_url}</targetUrl>
                    <zapPort>${robot.http_proxy_port}</zapPort>
                    <zapHost>${robot.http_proxy_host}</zapHost>
                    <activeScanStartingPointUrl>${robot.frontend_url}</activeScanStartingPointUrl>
                    <shouldStartNewSession>false</shouldStartNewSession>
                </configuration>
                <executions>
                    <execution>
                        <id>selenium-analyze</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>analyze</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
    </plugins>
</build>

```

### CA Service Virtualization
CA Service Virtualization can be accessed from Andon host on port 8001 and 2013. More information about [CA Service Virtualization](https://www.ca.com/us/products/ca-service-virtualization.html).

### SonarQube
SonarQube and its reports can be accessed from Andon host on port 9000. More information about [SonarQube](http://www.sonarqube.org/).

### Robot Framework
More information about [Robot Framework](http://www.robotframework.org/).
Robot Framework can be used through Maven plugin, so it is simply a maven install –task command in the andon.yml –file:
```yml
- job: test1-firefox
  tasks:
    - task: mvn clean install -Drobot.browser=firefox -Drobot.remote_url=http://hub:4444/wd/hub -Drobot.url=https://my.service.com -Drobot.tag=Portal
      build_path: .
      run_if_conditions: passed
```
### Cucumber
Cucumber-jvm can be used as test framework instead of Robot Framework. This is an option in case the team wants to develop the test automation
with Java and still use BDD (Gherkin) style as the test case description style. The Allure-framework is used for reporting of the test results.

For more information about Cucumber JVM and Allure, see: <br>
[https://cucumber.io/docs/reference/jvm](https://cucumber.io/docs/reference/jvm) <br>
[http://allure.qatools.ru/](http://allure.qatools.ru/) <br>
[https://github.com/allure-framework/allure-cucumberjvm](https://github.com/allure-framework/allure-cucumberjvm)

Running testcases will be made with 'mvn clean install' command.  The Cucumber report (Allure report) will be generated with 'mvn site' command.

Only two task-commands are needed in andon.yml:
```yml
tests:
  go_cd_agent_props:
    - java:8
    - maven
  test_services:
    robot_framework: false
    cucumber: true
  stages:
    - stage: AcceptanceTest
      jobs: 
        - job: run_tests
          tasks:
            - task: mvn clean install
            - task: mvn site
              run_if_conditions: any
              build_path: .
```
You need to modify your [maven pom](https://github.com/allure-examples/allure-cucumber-jvm-example/blob/master/junit/pom.xml) file to enable the Cucumber JVM and the Allure report.
Notice that 'allure-cucumber-jvm-adaptor' dependency contains Cucumber and Allure dependencies included already so there is no need to define them again in the pom.xml.
After running the maven tests the **Cucumber report** tab in the GoCD contains the Allure test case report.
Here is Cucumber BDD style test case description as an example:
```Cucumber
@catalog
Feature: Catalog integration tests

  Scenario: get catalog item
    Given catalog item exists at the database
    When i get the catalog item from rest
    Then catalog item name should be iPod touch
    And catalog item price should be 21.0
```
## Troubleshooting
### How to see all docker logs
`docker-compose –f docker-compose.<version>.yml logs –f`
### How to see Andon Engine -log
`docker-compose –f docker-compose.<version>.yml logs –f engine`
### How to stop a service
`docker-compose –f docker-compose.<version>.yml stop <service name>`
### How to start a service
`docker-compose –f docker-compose.<version>.yml start <service name>`
### How to set down a service
Used in case Andon is not responding. <br>
`docker-compose -f docker-compose.<version>.yml down -v --remove-orphans` <br>
Check which processes are up and running: <br>
`docker ps` <br>
Remove un-wanted processes: <br>
`docker rm –f <pid>` <br>
Check which networks are up and running: <br>
`docker network ls` <br>
Remove un-wanted networks: <br>
`docker network rm <pid>` <br>

### How to set up a service
Used in case down-command was given. <br>
`docker-compose -f docker-compose.<version>.yml up –d` <br>

### How to test your agent syntax
In case you want to test your agent syntax, login to the environment and run commands manually.
