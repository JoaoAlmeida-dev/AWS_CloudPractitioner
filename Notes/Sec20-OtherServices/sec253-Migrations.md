Next lecture [here](./sec257-moreServices.md)

# Section 20 Other services


## Cloud migration strategies - 7Rs

### Retire

* Turn off things you don't need
* Helps with reducing surface Appstream
* Save costs
* Focus attention on resources that must be maintained

### Retain

* Do nothing now
* Security, data compliance, 
* No business value

### Relocate

* Move app from on prem to aws
* Move ec2 to different VPC, AWS Account or region

### Rehost lift and shift

* Simple mirgations by re-hosting on aws 
* Migrate machines to aws 
* No cloud optimizations being done, app is migrated as is
* Cloud saves as much as 30% on costs

### Replatform lift and reshape

* EXAMPLE : Migrate database to [RDS](../Sec09-DBs/sec09-dbs.md) or application to [Elastic beanstalk](../Sec11-Deployments_ManagInfrastruct_scale/sec11-121-CloudFormation.md)
* Not changing the core architecture, but leverage some cloud optimizations
* Save time and money by moving to fully managed service or Serverless


### Repurchase Drop and shop

* Moving to diff product while moving to cloud
* Often you move to a Saas platform
* **Expensive** in short term but quick to deploy
* Example: CRM to Salesforce.com, HR to workday, CMS to Drupal

### Refactor / Re-architect

* Reimagine how app is architected using cloud native features
* Driven by the need of the business to add features and improve scalaility performance, security and agility
* Move from monolithic apps to micro-services
* Example: move an app to serverless architecture, use AWS S3


## AWS App discovery service

* Plan migration projects by gathering information about on-premuses data centers
* Server utilization data and dependency mapping are important for migrations

--

* Agentless discovery (AWS Agentless Discovery Connector)
  * VM inventory, configuration and performance history such as CPU, memory and disk usage.
* Agent-based Discovery (Application Discovery Agent)
  * Systems configuration, system performance, running processes, and details of the network connections between systems.

* Resulting data can be viewed within **AWS Migration HUB**


## AWS App Migration Service (MGN)

* Can do Lift and shift (rehost)
* Converts physical, virtual and cloud-based servers to run natively on AWS.

## AWS Migration evaluator

* Helps build a data-driven business case for migration to aws
* Provides clear baseline of what your organization is running today
* Install Agentless Collector to conduct broad-based discovery
* Take a snapshot of on-prem footprin, server dependencies, etc
* Analyze current state, define target state, then develop migration plan.

## AWS Migration HUB

#### Centralize migrations

* Central location to collect servers and app inventory data for the assessment, planning and tracking of migrations on AWS
* Helps accelerate migrations to AWS, automate Lift and shift
* **AWS Migration Hub Orchestration** - provides pre-built templates to save time and effort migrating enterprise apps (e.g. SAP, Microsoft SQL Server, etc )
* Supports migrations status updates from AWS App Migration Service (MGN) or Database Migration Service (DMS)

---
Next lecture [here](./sec257-moreServices.md)
