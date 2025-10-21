Next lecture [here](./sec16-199-summary.md)


# Section 16 Security

## Encryption

### Data at rest vs Data in transit

* **At rest**: data stored or archived on a device:
  * On a hard disk, on a RDS instance, in S3 Glacier Deep Archive, etc.
* **In transit (in motion)**: data being moved from one location to another
  * example: data transfer from on-premises to AWS, EC2 to DynamoDB, etc
  * Data transfered on the network

Ideally we should encrypt data in both states 
For this we use **encryption keys**.

### AWS KMS (Key Management Service)

AWS manages the encryption keys for us

* Encryption opt in:
  * EBS volumes
  * S3 buckets
  * Redshift
  * RDS database
  * EFS drives
* Encryption automatically enabled
  * CloudTrail logs 
  * S3 Glacier
  * Storage Gateway


### CloudHSM

AWS provisions encryption **hardware**

**We manage** the encryption keys

Dedicated Hardware (HSM = Hardware Security Module)

HSM device is tamper resistant, FIPS 140-2 Level 3 compliance.

### Types of KMS Keys

* Customer managed keys
  * Create and managed by customer
  * possibility of rotation policy
  * possibility of bring your own key
* AWS Managed Key:
  * Created, managed and used on the customer's behalf by AWS
  * Used by AWS services (aws/s3, aws/ebs, aws/redshift)
* AWS Owned keys:
  * Collection of keys an AWS service owns and manages to use in multiple accounts
  * AWS can use those to protect resources in your account (but cant view the key)
* CloudHSM Kyes (custom keystore)
  * Keys generated from your own CloudHSM hardware device
  * Cryptographic operations are performed within the CloudHSM cluster

### ACM AWS Certificate Manager

* Easy provision, manage and deploy SSL/TLS Certificates
* Used to provide in flight ecryption for wedbsites (HTTPS)
* Supports both public and private TLS certificates
* Free of charge for public TLS Certificates
* Automatic TLS certificate renewal
* Integrations with (Load TLS certificates on)
  * Elastic load balancer
  * Cloudfront Distributions
  * APIs on API Gateway

### AWS Secrets manager

Newer service - storing secrets

* Paid service
* Capability to force rotation of secrets every X days
* Automate generation of secrets on rotation (uses Lambda)
* Integration with Amazon RDS 
* Secrets are encrypted using KMS

Mostly meant for RDS integration 

### AWS Artifact (not really a service)

Portal that gives customers on-demand access to AWS compliance documentation and AWS agreements

**Artifact reports**- allows download aws security and compliance docs from third-party auditors, like AWS ISO certifications, Payments Card Industry (PCI), and system and organization Control (SOC) reports.

**Artifact Agreements** - Allows you to review, accept and tracks the status of AWS agreements such as the Business Associate Addendum (BAA) or the Health Insurance Portability and Accountability Act (HIPAA) for an individual account or in your org.

Can be used to support internal audit or compliance 

### Amazon GuardDuty

* Intelligent threat discovery to protect aws account
* Uses machine learning algorithms, anomaly detection, 3rd party data
* One click to enable
* Input data includes:
  * CloudTrail Event Logs
  * VPC Flow logs - unusual internet traffic
  * DNS Logs
  * Optional features : EKS audit logs, RDS & Aurora, EBS, Lambda, S3 Data events
* EventBridge rules for notifications
* Can protect agains CryptoCurrency attacks

### AWS Inspector

* Automated security assessments
* EC2 instances:
  * Leverage AWS System manager
* For container Images pushed to Amazon ECR
  * Assessment of container images as they are pushed
* For Lambda Functions
  * Identifies software vulnerabilities in function code and package dependencies
  * Assessment of functions as they are deployed
* Reporting and integration with AWS Security hub
* Send findings to AWS event Bridge

##### What does Inspector evaluate

**Remember**: Only for EC2 instances, Container images, and lambda functions

* Continuous scanning of the infrastructure, only when needed
* Package vulnerabilities 
* Network reachability
* Risk score is associated with all vulnerabilities for prioritization

### AWS Config

* Helps with auditing and recording compliance of AWS resources.
* Helps record configurations and changes over time.
* Possibility of storing configuration data into S3 (Analyzed by Athena).
* Questions that can be solved by AWS Config:
  * Is there unrestricted SSH access to my security group.
  * Do my buckets have any public access?
  * How has my ALB configuration changed over time?
* You can recieve alerts (SNS notifications) for any changes .
* AWS Config is a per-region service.
* Can be aggregated accross regions and accounts.

### AWS Macie

Fully managed data security and data privacy service that uses machine learning and pattern matching to discover and protect sensitive data in AWS

Helps identify and alert to sensitive data, such as personally identifiable information (PII)

### AWS Security hub

Central security tool to manage security across multiple aws accounts

Dashboard showing current security and compliance status

Automatically aggregates alerts in predefined or personal findings formats from various aws services and aws partner tools

### Amazon Detective

Analyzes, investigares and quickly identify **root cause of security issues** or suspicious activities (using ML and graphs)

Automatically collects and processes events from VPC FLow Logs, Cloudtrail, Guardduty and create a unified view.

Produces visualizations with details and context to get to the root cause.

### AWS Abuse

User can report AWS resources that may be used for abusice or ilegal purposes..

Abusive & prohibited behaviours are:
* Spam - receiving undesired emails from aws owned ips, websites and forums spammed by aws resources.
* Port scanning - sending packets to your ports to discover the unsecured ones
* DoS or DDoS atacks - AWS owned IP addresses attempting to overwhelm or crash your servers / softwares
* Intrusion attempts - logging in on your resources
* Hosting objectionable or copyrighted content - distributing ilefal or copyrighted content without content
* Distributed malware - AWS resources distributing softwares to harm computers or machines.

### Root user privileges

Root user = account owner

* Has complete access to all AWS services and resources
* Lock away your aws root user access keys
* Do not use root account for everyday tasks, even administrative tasks
* Actions that can **only** be performed by the root user
  * **Change account settings**  (account name, email address, root user password, root user access key)
  * View certain tax invoices
  * **Close account**
  * Restore IAM user permissions
  * **Change or cancel AWS Support plan**
  * **Register as a seller in the reserved instance marketplace**
  * Configure an Amazon S3 bucket to enable MFA
  * Edit or delete an amazon S3 bucket policy that includes an invalid VPC ID or VPC endpoint ID
  * Sign up for GovCloud

### IAM Access Analyzer

Finds which resources are shared externally
* S3 buckets
* IAM roles
* KMS keys
* Lambda functions and layers
* SQS queues
* Secrets manager secrets

Define zone of trust = AWS account or aws organization

Flags any access to resource from outside zone of trust as **findings**


---
Next lecture [here](./sec16-199-summary.md)
