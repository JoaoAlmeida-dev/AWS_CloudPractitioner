Next lecture [here](./222-savingsPlan.md)

# Section 18 Account management


# Pricing models

## Pay as you go

Pay for what you use

## Save when you reserve

Minimize risks, predictability manage budgets, comply with long-term requirements

Reservations available for EC2 reserved instances, DynamoDB reserved capacity, ElastiCasche reserved nodes, RDS Reserved instance, Redshift Reserved Nodes.

## Pay less by using more

Volume-based discounts
 

## Pay less as AWS grows

# Free tiers & services

* IAM
* VPC
* Consolidated billing
* Elastic beanstalk *
* CloudFormation *
* Auto Scaling Groups *


 *You pay for the resources created by these services


Free tier: https://aws.amazon.com/free/

# Compute pricing

## Compute pricing EC2
* On demand instances:
  * min: 60s
  * pay per second or per hour
* Reserved instances
  * up to 75% discount 
  * 1 or 3 year commitment
  * all upfront, partial upfront, no upfront
* Spot instances:
  * up to 90% discount
  * bid for unused capacity
* dedicated host:
  * on demand
  * reservations for 1 or 3 year commitment
* Savings plans as an alternative to save on sustained usage

## Lambda and ECS

* Lambda:
  * pay per call
  * pay per duration
* ECS: 
  * EC2 launch type model: No fees for ecs service but we pay for all resources stored and created
* Fargate
  * Pay for each container VCPU and memory resources allocated to container

## S3

* Storage classes:
  * S3 standard
  * S3 infrequent access
  * S3 one zone IA
  * S3 intelligent tiering
  * S3 Glacier
  * S3 Glacier Deep Archive
* Number and size of objects: price can be tiered based on Volume
* Number and type of requests
* Data transfer OUT of the S3 region
* S3 Transfer acceleration
* Lifecycle transitions

Similar service EFS

## EBS
* Volume type (based on performance)
* Storage volume in GB per month provisioned
* IOPS:
  * General purpose SSD included
  * Provisioned IOPS SSD: Provisionned ammount in IOPS
  * Magnetic: number of requests
* Snapshots:
  * Added data cost per GB per month
* Data transfer:
  * Outbound data transfer are tiered for volume discounts
  * Inbound is free

## Database - RDS

* Per hour billing
* Database characteristics:
  * Engine
  * Size
  * Memory class
* Purchase type:
  * on demand
  * Reserved instances (1 or 3 years) with required up front
* Backup storage: there is no additional charge for backup storage up to 100% of you total database storage for a region
* Additional Storage (per gb per month)
* Number of input and output requests p/month
* Deployment type:
  * Single az vs multi az
* Data transfer:
  * Outbound data transfer are tiered for volume discounts
  * Inbound is free

## Cloudfront - content delivery

Pricing is different accross different geographic regions

* Aggregated for each edge location, then applied to your bill
* Data transfer out (volume discount)
* Number of HTTP/HTTPS requests


# Networking costs in AWSS per GB - simplified


## Communication between ec2 instances

* Free for trffic **IN**
* In same Availability zone:
  * Free if using private IP
* In diff Availability zones:
  * **0.01$** if using **Private** IP
  * 0.02$ if using Public IP
* In diff Regions:
  * 0.02$ 

Use private IP instead of Public IP for good savings nad bettwer performance 

Use same AZ for max savings (at the cost of high availability)

---
Next lecture [here](./222-savingsPlan.md)
