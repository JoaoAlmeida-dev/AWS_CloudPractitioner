Next lecture [here](./sec268-WellArchTool.md)


# Section 21 Architecting

# Well architected framework

* Stop guessing capacity needs
  * Use auto scaling
* Test system at production scale
  * Can test system at production scale for example for 1 hour.
* Automate to make architectural experimentation easier
  * Cloudformation, infrastrucutre as code to deploy architecture on diff accounts and regions
* Allow for arch to evolve
  * Design based on changing requirements
* Drive arch through data
* Improve through game days
  * Simulate apps for flash sale days
  * E.G. chaos monkey that terminates ec2 instances on prod

## AWS Cloud best practices - Desgin principles

* Scalability: vertical + horizontal
* Disposable Resources: servers should be disposable & easily configured
* Automation: Serverless, I
* Loose coupling:
  * Monoliths should be broken down into smaller loosely coupled components
  * A change or failure in one component should not cascade to other components
* Services, not servers
  * Dont just use EC2
  * Use managed services, databases, serverless, etc!


## Pillars

* Operational excellence
* Security
* Reliability
* Performance efficiency
* Cost optimization
* Sustainability

Not something to balance or trade-offs, they are a synergy, all work hand in hand


### Operational excellence

* Ability to run and monitor systems to deliver business value and ocntinually improve supporting processes and procedures
* Design principles:
  * Perform operations as **code** - Infra as code
  * Make **frequent, small, reversible** changes - So that in case of any failure, you can reverse it
  * **Refine operations procedures** frequently - And ensure that team members are familiar with it
  * **Anticipate** failure
  * Learn from **all** operational failures
  * Use managed services - to reduce operational burden
  * Implement observability for actionable insights - performance reliability, cost
  
* Prepare
  * Cloud formation
  * Aws config
* Operate
  * Cloud formation
  * AWS Config
  * Cloudtrail
  * Cloudwatch
  * X-ray 
* Evolve
  * CLoud formation
  * CICD
    * Code build
    * Code commit
    * Code deploy
    * Code Pipeline
  
### Security


* Implement strong identification foundation - Centralize privilege management and reduce/eliminate reliance on long-term credentials
  * Least privilege - IAM
* Enable traceability
  * Integrate logs and metrics with system to automatically respond and take action
* Security at all layers
  * Edge network, VPC, subnet, load balancer, ec2, operating system and application
* Automate security best practices
* Protect data in transit and at rest
  * Encryption, tokenization, access control
* Keep people away from data
  * 
* Prepare for security events

---

* Identity and access management:
  * IAM
  * AWS-STS
  * MFA token
  * AWS Organizations
* Detective controls
  * AWS Config
  * AWS Cloudtrail
  * AWS Cloudwatch
* Infrastructure Protection
  * Amazon cloudfront
  * Amazon VPC
  * AWS Shield
  * AWS WAF
  * Amazon inspector
* Data Protection
  * KMS
  * S3
  * Elastic load balancing (ELB)
  * Amazon EBS
  * Amazon RDS
* Incident Response
  * IAM
  * AWS CloudFormation
  * Amazon Cloudwatch events
  
### Reliability

Ability of system to recover from infra or service disruptions **dynamically** aquire resources to meet demand

Mitigate disruptions such as misconfigurations or transient network issues

**Design principles:**

* Test recovery procedures:
  * Automation to simulate diff failure or to recreate scenarios that led to failures before
* Automatically recover from failure
  * Anticipate and remediate failures before they occur
* Scale horizontally to increase aggregate system availability
  * Distribute requests among dif resources to ensure **no** common point of failure
* Stop guessing capacity
  * Maintain the optimal level to satisfy demand without over or under provisioning - **Auto scaling**
* Manage change in automation
  * Automation to make changes to infrastructure

AWS Services:
* Foundations
  * IAM
  * Amazon VPC
  * Service Limits
  * AWS Trusted advisor
* Change management
  * AWS Auto scaling
  * AWS Cloudwatch
  * AWS Cloudtrail
* Failure management
  * Backups
  * AWS Cloudformation
  * S3 / S3 glacier
  * Route 53


### Performance efficiency

Use computation resources efficiently

* Design principles
  * Democratize advanced technologies
  * Go global in minutes
  * Use serverless architectures
  * Experiment more often
  * Mechanical sympathy - Be aware of all AWS services
* Services
  * AWS Auto scaling
  * Lambda
  * EBS - Elastic block store
  * S3
  * RDS - database
* Review
  * Cloud formation
  * AWS News blog
* Monitoring
  * Cloudwatch
  * Lambda
* Tradeoffs
  * RDS vs autora
  * Elasticache - improve read performance
  * Snowball - trucks
  * Cloudfront - global in minutes but possibility for things to be cached on frontend for a day

### Cost optimization

Run systems that deliver business value at the lowest $$$ price point

* Design principles
  * Adopt consumption mode - pay only what you use - lambda
  * Measure overall efficiency - use cloudwatch
  * Stop spending money on data center operations
  * Analyze and attribute expenditure - Use tags to track cost of each app - get ROI for each app
  * Use managed and app level services to reduce cost of ownership - 
* Expenditure awareness
  * AWS Budgets
  * AWS Cost and usage report
  * AWS Cost explores
  * Reserved instance reporting
* Cost effective resources
  * Spot instances - can we use them?
  * Reserved instances
  * AWS Glacier
* Matching supply and demand
  * Auto scaling
  * Lambda
* Optimizing over time
  * AWS Trusted advisor
  * AWS Cost and Usage report
  * AWS News blog

### Sustainability

Minimizing the env impact of running cloud workloads

* Design principles 
  * Understand your impact - establish performance indicators
  * Establish Sustainability goals - Long
  * Maximize utilization
  * Anticipate and adopt new, moreefficient hardware and software offerings
  * Use managed services - reduced ammount of infrastructure
  * Reduce downstream impact of clod workloads
* Services
  * EC2 auto scaling
  * Serverless offerings - lambda, fargate
  * Cost explorer
    * AWS Graviton 2
    * EC2 T instances
    * Spot instances
  * EFS-IA
    * S3 Glacier
    * EBS COld HDD volumes
  * S3
    * S3 lifecycle configurations
    * S3 intelligent tiering
  * AWS Data lifecycle manager
  * Databases
    * RDS Read replicas
    * Aurora Global DB
    * DynamoDB Global Table
    * CloudFront    

---
Next lecture [here](./sec268-WellArchTool.md)
