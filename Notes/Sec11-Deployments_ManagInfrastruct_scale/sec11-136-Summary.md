Next section [Sec12-GlobalInfrastructure](../Sec12-GlobalInfrastructure/sec12-138-GlobalInfra.md)
# Section 11 Deployments

## Summary

### Deployment services

* CloudFormation : (AWS only)
  * Infrastructure as code, works with almost all AWS resources
  * Repeat across Regions and Accounts
* Beanstalk (AWS Only)
  * Platform as a service (Paas), limited to certain programming languages or Docker
  * Deploy code consistently with a known architecture: ex, ALB + EC2 + RDS
* CodeDeploy (hybrid): deploy and upgrade any app onto servers
* Systems Manager (hybrid): patch, configure and run commands at scale

### Developer services

* CodeCommit: Store code in private git repository (version controlled)
* CodeBuild: Build and test code in AWS
* CodeDeploy: Deploy code onto servers
* Code Pipeline: Orchestration of pipeline (from code to build to deploy)
* CodeArtifact: Store software packages / dependencies on AWS
* CodeStar: Unified view for allowing devs to do CICD and code
* Cloud9: Cloud IDE with collaboration
* AWS CDK: Define cloud infrastructure using a programming language

---
Next section [Sec12-GlobalInfrastructure](../Sec12-GlobalInfrastructure/sec12-138-GlobalInfra.md)
