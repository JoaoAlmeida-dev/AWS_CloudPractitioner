Next section [Sec11-Deployments_ManagInfrastruct_scale](../Sec11-Deployments_ManagInfrastruct_scale/sec11-121-CloudFormation.md)

# Section 10 Others

## Summary

* `Docker` : container tech to run apps
* `ECS` : Run Docker containers on EC2 instances
* `Fargate` : 
  * Run Docker containers without provisioning infrastructure
  * Serverless offering (no EC2 instances)
* `ECR` : Private Docker images repository
* `Batch` : Run batch jobs on AWS accross managed EC2 instances
* `Lightsail` : predictable & low pricing for simple apps and Dbs stacks

### Lambda summary
* What:
  * Serverless
  * Function as a service
  * Seamless scaling
  * Reactive
* Billing:
  * By time run x Ram provisioned
  * By nuber of invocations
* Language support:
  * Many languages except (arbitrary) Docker
* Invocation time: up to 15 minutes
* Use cases:
  * Example: Create thumbnails for images uploaded onto S3
  * Run serverless cron job
* API Gateway: expose Lambda functions as HTTPS API


---
Next section [Sec11-Deployments_ManagInfrastruct_scale](../Sec11-Deployments_ManagInfrastruct_scale/sec11-121-CloudFormation.md)
