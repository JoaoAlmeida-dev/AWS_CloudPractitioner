Next lecture [here](./sec11-126-CodeTools.md)

# Section 11 Deployments

## CloudFormation

Declarative way of outlining AWS infrastructure, for any resources (Most are supported)

We can have a file that outlines infrastructure as code and then CloudFormation creates the infrastructure automatically, in the right order, with the exact config specified.

### Benefits

* Infrastructure as code
  * No resources are manually created, excellent for control
  * Changes to infrastructure are reviewed through code
* Cost
  * Each resouce within the stack is tagged with an identifier so you can easily see how mich a stack costs you.
  * Estimate costs of resources using CloudFormation template
  * Savings strategy: In Dev you could automate deletion of templates at 5PM and recreate them at 8AM safely.
* Productivity
  * Ability to destroy and re-create an infrastructure easily
  * Automated generation of Diagrams
  * Declarative programming
* Dont re-invent the wheel
  * Leverage existing templates on the web
  * Leverage the documentation
* Supports almost all AWS resources
  * Can use "custom resources" for resources that are not supported

### CloudFormation + App composer

* Generates Diagrams:
  * Can see all resources
  * All relations between the components


## CDK - Cloud Dev kit

* Define cloud infrastructure using other programming languages:
  * JS / TS, Python, Java, .NET
* Code is "compiled" into CloudFormation template (JSON/YAML)
* Deploy infrastructure and app runtime code together
  * Great for Lambda functions
  * Great for Docker containers in ECS/EKS

## Beanstalk

Dev centric view of deploying an app on aws

* Uses all components seen before: EC2, ASG, ELB, RDS, etc...
* But all in one view 
* Still have controll over configuration

Beanstalk = Platform as a service (Paas)

Free but pay for underlying resources

### Elastic Beanstalk

* Managed service
  * Instance config / OS is handled by Beanstalk
  * Deployment strategy is configurable but performed by Elastic BeanStalk
  * Capacity provisioning
  * Load balancing and auto-scaling
  * App health-monitoring and responsiveness
* Responsibility of the dev:
  * Just the application code - great for devs on the cloud
* Three architecture models:
  * Single Instance deployment: good for dev
  * LB + ASG: great for production or pre-production web apps
  * ASG only: great for non-web apps in prod (workers, etc)

Support for many languages:
* GO, Java SE/Tomcat, .NET, NodeJS, PHP, Python, Ruby, Packer builder, Single container Docker, Multi container Docker, Preconfigured Docker.

### Health monitoring

* Health agent pushes metrics to CloudWatch
* Checks for app health, publishes health events


---
Next lecture [here](./sec11-126-CodeTools.md)
