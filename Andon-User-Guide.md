# Andon overview
Andon is a Continuous Delivery (CD) platform and boilerplate which uses Docker container based testing environments with multiple different resources and tools. To achieve this, Andon utilizes GoCD, Docker containers, Robot Framework and Service Virtualization. Also OWASP ZAP, Selenium grid, SonarQube and HP Fortify can be utilized. The main benefit is to get all of these services deployed as a part of your CD pipe as easily as possible.
Image 1 is an overview of how the system works. There is also possibility to run tests on outside hosts if that is needed. Main point is to have all defined (code, tests, cd pipe configuration, deployment scripts) in source code which GoCD then executes when it detects a change on your SCM system. 


# Abbreviations
CD	Continuous Delivery
E2E	End to End
SVN	Subversion, version control system
GIT	Version control system
GitHub 	Version control system and internet hosting service
SCM	Software Configuration Management
SV	Service Virtualization

# Prerequisites for Andon
## Environment requirements
Ubuntu 14.0.4
CentOS 7
Docker 1.13
Docker Compose 1.10

## SW Project requirements
Minimum requirement for your project is to have something compilable in version control system. It is possible to install the build and test tools on fly to the environments and there are a couple of predefined supported compiling environments available (Table 1). Then you add a minimum andon.yml file to your root folder in your version control system. Basically one andon.yml file defines one pipeline in your whole continuous delivey pipeline.

To fully utilize Andon possibilities like create test environments on Andon host you need to have Docker image and Docker Compose files created for the components. Andon.yml files can be defined for integration and E2E acceptance testing. These files need to be located in your project's SCM source code tree. Please review Andon demo application for examples. Project is using either GIT or SVN as a version control system.

If you use CA Service Virtualization (SV) you need to have an SV MARI file of your recordings added to the SCM project tree where you want to use them. The instructions for recording existing interfaces are in the SV User Guide (https://docops.ca.com/devtest-solutions/8-0/en/using/using-ca-service-virtualization)

## List of supported compiling environments
||Build automation tool and version|Docker image name|go_cd_aent_props in Andon.yml|
|-----|---------------------------------|-----------------|-----------------------------|
|Java 7 | maven3 | andon/andon-gocd-agent-java7-maven3 | java:7 
|Agent   | Build automation tool and version  | Docker image name  | go_cd_aent_props in Andon.yml |
|---|---|---|---|
| Java 7 | maven3   |  andon/andon-gocd-agent-java7-maven3   | java:7 maven  |
| Java 8 | maven3   |  andon/andon-gocd-agent-java8-maven3   | java:8 maven |
| NodeJS | npm4  | andon/andon-gocd-agent-npm4  |   |
| NodeJS | npm5  | does not exists yet  |   |
| NodeJS | npm4  | does not exists yet  |   |
| Clojure | Leiningen  | andon/andon-gocd-agent-java8-clojure-leiningen  | java: 8 clojure leiningen  |
| Ansible | Ansible  |  andon/andon-gocd-agent-ansible | ansible |
| Robot Framework  | Python 2.7  | andon/andon-gocd-agent-python2.7-robot  | robot_framework: true  |
| Python  | Python 2.7  | andon/andon-gocd-agent-python2.7 | python: 2.7  |
| Python  | Python 3.5  | andon/andon-gocd-agent-python3.5 | python: 3.5  |
Table 1: List of supported compiling environments
## Minimum/recommended requirements
# Installation
# Setup
# Andon.yml parameters
# Template
# Materials
# Conginuous Delivery tools in Andon
## GoCD
## Selenium Grid
## OWASP ZAP
## CA Service Virtualization
## SonarQube
## Robot Framework
## Cucumber
# Troubleshooting
## How to see all docker logs
## How to see Andon Engine -log
## How to stop a service
## How to start a service
## How to set down a service
## How to set up a service
## How to test your agent syntax

