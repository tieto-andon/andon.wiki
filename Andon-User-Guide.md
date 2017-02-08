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

| Agent   | Build automation tool and version  | Docker image name  | go_cd_aent_props in Andon.yml |
|---|---|---|---|
| Java 7 | maven3   |  andon/andon-gocd-agent-java7-maven3   | java:7 <br> maven  |
| Java 8 | maven3   |  andon/andon-gocd-agent-java8-maven3   | java:8 <br> maven |
| NodeJS | npm4  | andon/andon-gocd-agent-npm4  |   |
| NodeJS | npm5  | does not exists yet  |   |
| NodeJS | npm4  | does not exists yet  |   |
| Clojure | Leiningen  | andon/andon-gocd-agent-java8-clojure-leiningen  | java: 8 <br> clojure <br> leiningen  |
| Ansible | Ansible  |  andon/andon-gocd-agent-ansible | ansible |
| Robot Framework  | Python 2.7  | andon/andon-gocd-agent-python2.7-robot  | robot_framework: true  |
| Python  | Python 2.7  | andon/andon-gocd-agent-python2.7 | python: 2.7  |
| Python  | Python 3.5  | andon/andon-gocd-agent-python3.5 | python: 3.5  |
Table 1: List of supported compiling environments

## Minimum/recommended requirements
|   | Minimum | Recommended |
|---|---------|-------------|
| vCPU | 2 x vCPU | 8 x vCPU |
| Memory | 8 GB RAM | 24 GB RAM |
| Disk | 70 GB | 500 GB |
Table 2: Minimum/recommended requirements

# Installation
You can deploy Andon from Tieto DevOps Space or by contacting Andon-users for an on-site installation in slack-channel. 

•	[Tieto DevOps Space Installation](http://tds.tieto.com/) <br>
•	[On-Site installation] (https://tietodevops.slack.com)

# Setup
1. Open Andon Engine url (http://<hostname>:8891) in browser.

a) Select the version control system (GIT/SVN) your project is using.

b) Fill in username/password and project url, branch and working directory. Note that you can add several urls for Andon and only https is supported. You need to fill in projects in dependency order.

c) In case there are multiple projects to import and they have dependencies mentioned in andon.yml, those projects needs to imported in correct order.

d) Select **Import**

2) Select **Settings**

a) Fill in needed Environment value name(s) and value(s). If you want value to be unseen, please select Secure check box to crypt the value.

b) Select **Add** to fill in created environment value name and value.

c) Select **SSH keys** tab to fill in SSH private key name and key. Once SSH key has been uploaded, it can be used in the scripts from directory /etc/andon/ssh_keys 

d) Select **GoCD tab** to change the scale of current agents or update agent version. In case one wants to have own agent, contact via Andon-slack-channel. User may install missing tools to agent on the fly.

3) Select GoCD

a) Pipelines are created and you can see all projects that were defined earlier. More information from [GoCD user guide](https://github.com/gocd/docs.go.cd) 

b) Each projects can be explored by selecting links inside of the project block.

# Andon.yml parameters
Andon.yml is configuration file for Andon.
Every project needs to have its own andon.yml-file which should be placed in the projects in the projects root directory.
### General
General is optional, common pipeline properties which are defined for whole project.
```
    general:
       whitelist: 	
          true – pipeline is started if project code is changed 
          false – pipeline is started if any code is changed in the same repository
       pipeline_base_name: 
          <name> - it is used in pipeline, name is fetched from pom.xml, but if it is defined here separately,
          this is used in pipeline.
       dependency:
          Project (pipeline) name and its stage. Note, if project name is changed in pipeline_base_name, that 
          will be used.
```
### Pre-stage
Pre-stage is optional and is executed before any other stages. This may be useful when deploying test environments somewhere else or resetting test data on test databases.
```
    pre_stage:  
	    go_cd_agent_props:  - defines in which go_cd_agent commands are executed
            custom_cmd:  - defines which commands are executed in agent. 

```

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

