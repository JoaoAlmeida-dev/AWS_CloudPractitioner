Next lecture [here](./221-pricing-models.md)

# Section 18 Account management

# AWS Organizations

* Global service
* Managem multiple AWS accounts
* Cost benefits
  * Consolidated billing
  * Aggregated usage
  * Pooling of reserved Ec2 instances
* Api available to automate AWS Account creation
* Restrict account priviliges using Service control policies (SCP)

 ## Multi Account Strategies

 Better resource isolation

 ## Service Control policies (SCP)

 * Whitelist or blacklist IAM actions
 * Applied at OU (organizational unit) or Account level
 * Does not apply to master acc
 * SCP is applied to all uesrs and roles of account including root
 * SCP does not affect service-linked roles
   * Service-linked roles enable other AWS services to integrate with AWS Organizations and can't be restricted by SCP's
 * SCP must have an explicit allow (does not allow anything by default)
 * Use cases:
   * Restrict access to certain services (for example~: cant use EMR)
   * Enforce PCI compliance by explicitly disabling services


## AWS Control tower

Easy way to set up and govern a secure and compliant multi/account aws environment based on best practices

* Runs on top of AWS Organizations
* Automatically sets up AWS Organizations

# AWS RAM

AWS Resource Access Manager

* Share AWS resources that you own with other AWS accounts
* Share with any account or within Organization
* Avoid resource duplication!
* Supported resources include Aurora, VPC Subnets, Transit, Gateway, Route 53, EC2 Dedicated Hosts, License Manager COnfigurations

# AWS Service Catalog

Self service portal to **quickly** launch a set of authorized products pre-defined by admins.

Ex: Virtual machines, databases, storage options, etc...

---
Next lecture [here](./221-pricing-models.md)
