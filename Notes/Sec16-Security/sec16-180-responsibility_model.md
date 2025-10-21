Next lecture [here](./sec16-181-dd0s.md)

# Section 16 Security

## Shared Responsibility model

* AWS responsibility - security `of` the cloud
  * Protecting infrastructure
  * Managed services like S3, DynamoDB, RDS, etc
* Customer responsibility - security `in` the cloud
  * For EC2 instance, customer is responsible for management of the guest OS (inc: security patches and updates), firewall & network configuration, IAM
  * Encrypting app data 
* Shared controls:
  * Patch management
  * Configuration Management
  * Awareness
  * Training

[Diagram here](https://aws.amazon.com/compliance/shared-responsibility-model)
## Examples

### RDS

|AWS | User|
|-|-|
|Manage underlying EC2 instance, disable ssh| Check ports/Ip / security group inbound rules in DB's security groups|
|Automated db patching| In-Database user creation and permissions|
|Autpmated os patching| Creating a database with or without public access|
|Audit underlying instance and disks & guarantee it functions|Ensure parameter groups or DB is configured to only allow SSL connections|
|| Database encryption setting|
|||

### S3
|AWS | User|
|-|-|
|Guarantee user gets unlimited storage|Bucket configuration|
|Guarantee user gets encryption|Bucket policy / public setting|
|Ensure separation of data between diff customers| IAM user and roles |
|Ensure AWS employees can't access data|Enabling encryption|

Next lecture [here](./sec16-181-dd0s.md)
