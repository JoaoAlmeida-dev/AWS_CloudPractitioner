Next lecture [here](./sec11-133-SSM.md)

# Section 11 Deployments

## CodeDeploy

Deploy app automatically

No need for Beanstalk or CloudFormation

* Works with EC2 and On-Prem servers
* Hybrid service
* Server/Instances must be provisioned and configured ahead of time with codeDeploy Agent

Can deploy new app version on ec2 or on-prem servers.

## CodeCommit

Competes with GitHub / GitBucket / Gitlab/ etc...

* Source control
* Easy to collaborate with other devs, using Git
* Code changes automatically versioned

Benefits:
* Fully managed
* Scalable & highly available
* Private, Secured, Integrated with AWS

## CodeBuild

Builds code on the cloud

* Compiles source code
* Runs tests
* Produces packages ready to be deployed

`CodeBuild` retrieves code from `CodeCommit` and builds artifacts ready to be deployed.

Benefits: 
* Fully managed, serverless
* Continuously scalable & highly available
* Secure
* Pay as you go pricing - only pay for build time 

## CodePipeline

Orchestrate different steps of a gitops pipeline

* Code  → Build → Test → Provision → Deploy
* Basics for CICD

Benefits
* Fully managed
* Compatible with COdeCommit, CodeBuild, CodeDeploy, Elastic Beanstalk, CloudFormation, 3rd party services (GitHub) & custom plugins...
* Fast delivery & rapid updates 

## CodeArtifact

Software packages depend on each other to be built (code dependencies)

* Storing and retrieving packages is called `artifact management`

`CodeArtifact` is a secure, scalable and cost-effective artifact management for software development.

Works with common dependency management tools such as Maven, Gradle, npm, twine, pip and NuGet.

Developers and CodeBuild can then retrieve dependencies straight from CodeArtifact.

## CodeStar or CodeCatalyst

`Discontinued as of July 2024 - new name CodeCatalyst`

Unified UI to easily manage software development activities in one place.

Unifies CodeCommit, CodeDeploy, CodePipeline, etc in one place.

Quick way to get started to correctly set-up CodeCommit, CodePipeline, CodeBuild, CodeDeploy, Elastic Beanstalk, EC2, etc

Can edit code in the cloud using aws Cloud9

## Cloud9

Cloud IDE writing, running and debugging code.

* Used within the web browser
* No setup required
* Allows for code collab in real time (pair programming)


---
Next lecture [here](./sec11-133-SSM.md)
