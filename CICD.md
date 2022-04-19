# CICD

* **Commit** - New coders are integrated to the base code
* **Build** - source code converted into the executable form
* **Test** - Checks the interaction between build if the app is working
* **Deploy** - Deploy the app to Production

# Benefits of using CICD
* Automated Deployments
* Automated testing and vulnerability scanning
* Clear traceable build process
* System of records

# What should you need to use GitLab CICD
* Code hosted on Git
* Sequentially defined scripts in a YAML file
* YAML file in a root path
* Name of the file: .gitlab-ci.yml

# GitLab Pipelines
* **Stages** - Which defines when to run jobs. For example. Stages that runs tests after stages that compiles code. 
* **Jobs** - Which defines when to do. For example. job that compiles and test code.

# GitLab Runners
* Runners are applications that executes gitlab jobs as a part of pipeline
* GitLab provides public runners
* You can self manage your own runners on private infrastructure

# The CICD YAML File Structure: .gitlab-ci.yml
```
stages:
  - build
  - test 
  - deploy

image: alpine

build_a:
  stage: build
  script:
    - echo "This job build something"

build_b:
  stage: build
  script:
    - echo "This job build something else"

test_a:
  stage: test
  script:
    - echo "This job test something"

test_b:
  stage: test
  script:
    - echo "This job test something else"

deploy_a:
  stage: deploy
  script:
    - echo "This job deploy something"

deploy_b:
  stage: deploy
  script:
    - echo "This job deploy something else"
```
VIDEO Referance 
1. [CICD Pieline and GitLab installation on local](https://www.youtube.com/watch?v=HSV-Kky9N5E)
2. [Building a Kubernetes CI/CD Pipeline with GitLab and Helm](https://www.youtube.com/watch?v=8Ao5WcMJJ2c)