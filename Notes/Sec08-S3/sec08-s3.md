Next section [Sec09-DBs](../Sec09-DBs/sec09-dbs.md)

# Section 8 S3 

### Use cases
* Backup and storage 
* Disaster recovery
* Archive
* Application hosting
* Media Hosting
* Data lakes
* Software delivery
* Static website

### Buckets

S3 allows the storage of objects(files) in "Buckets" (directories)

Buckets are defined at `region` level

Buckets must have a `globally unique name` (accross all region and all accounts)


### Objects

Objects (files) have a key.

The key is the `full` path

* s3://my-bucket/my_file.txt
* s3://my-bucket/my_folder/another_folder/my_file.txt
  
The key is composed of <span style="color:yellow">prefix</span> + 
<span style="color:green">object name</span>

* s3://my-bucket/
<span style="color:yellow">my_folder / another_folder</span> /
<span style="color:green">my_file.txt</span>


There is `no` concept of directories within buckets

#### Composition of objects

* Object values are the content of the body.
  * Mac object size is 5tb
  * If uploading more than 5gb, must use "multi-part upload"
* Metadata (List of tect key / value pairs - system or user metadata)
* Tags (Unicode key / value pair - up to 10) - useful for security / lifecycle
* Version ID (if versioning enabled)


## Security

* User based
  * IAM policies
* Resource-based
  * Bucket Policies - bucket wide rules from the S3 console - allows cross account
  * Object access control list (ACL) - finer grain (can be disabled)
  * Bucket access control list (ACL) - less common (can be disabled)

Note : an IAM principal can access an S3 object if
* The user IAM permissions `allow` it `OR` the resource policy Allows it
* `AND` there's no explicit deny

Encryption: encrypt onjects in Amazon S3 using encryption keys.

### Bucket policies

* JSON based policies
  * Resources: buckets and objects
  * Effect :allow or deny
  * Actions: Set of api to allow or deny
  * Principal: the account or user to apply the policy to 
* Use S3 bucket policy to:
  * Grant public access to the bucket
  * Force objects to be encrypted at upload
  * Grant access to anotehr account (cross account)

Example:
``` json
{
    "Version":"2012-10-17",
    Statement: [
        {
            "Sid":"PublicRead",
            "Effect":"Allow",
            "Principal":"*",
            "Action":[
                "s3:GetObject"
            ],
            "Resource":[
                "arn:aws:s3:::examplebucket/*"
            ]
        }
    ]
}
```

## Static websites on S3

S3 can host static websites and have them accessible on the internet.

Need to have public read - with an S3 bucket policy

## S3 storage classes

* S3 standard - general purpose
* S3 standard infrequent access (IA)
* S3 One Zone Infrequent access
* S3 Glacier Instant Retrieval
* S3 Flexible Retrieval
* S3 Glacier Deep Archive
* S3 Intelligent Tiering

Can move between classes manually or using S3 Lifecycle configurations

## S3 Durability and availability

### Durability
* High durability - 99.999999999%, 11 9s - chance to lose an object on an s3 bucket
* If you store 10.000.000 objects with S3, you lose one every 10.000 years
* Same for all storage classes

### Availability

* Measures how readily available a service is
* Varies depending on storage class
* Example: S3 standarrd has 99.99% availability = not available 53 minutes a year

### S3 standard - General purpose

* 99.99% availability
* Used fore frequently accessed data
* Low latency and high throughput
* Sustain 2 concurrent facility failures

Use cases: Big data analytics, mobile and gaming apps, content distribution

### S3 infrequent access

* Less frequently accessed but requires rapid access when neeeded
* Lower cost than S3 standard

#### S3 standard infrequent access (S3 standard IA)

* 99.9% availability
* Use cases: Disaster Recovery, backups

#### S3 One Zone infrequent access ( S3 One Zone-IA)
* High durability (99.999999999% 11 9s) in a `single` AZ; Data `lost` when AZ is destroyed.
* 99.5% availability
* Use case: Storing secondary backup copies of on-premise data, or data yopu can recreate.

#### S3 Glacier Storage 

* Low cost object storage meant for archiving / backup
* Pricing: price for storage + object retrieval cost

##### S3 Glacier instant retrieval
* Millisecond retrieval, great dor data accessed once a quarter
* Minimum storage duration of 90 days

##### S3 Glacier Flexible Retrieval (formerly amazon s3 glacier)
* Types
  * Expedited (1 to 5 minutes)
  * Standard (3 to 5 hours )
  * Bulk (5 to 12 hours) - free
* Minimum storage duration of 90 days

##### S3 Glacier Deep Archive - for long term storage
* Standard (12 hours), bulk (48 hours)
* Minimum storage duration of 180 days

### S3 Intelligent tiering

* small mnthly monitoring and auto-tiering fee
* Moves objets automatically between access tiers based on usage
* There are no retrieval charges in s3 interlligent tiering

--

* Frequent access tier ( automatic) default tier
* Infrequent access tier(automatic): objects not accessed for 30 days
* Archive Instant access tier (automatic): objects not accessed for 90 days
* Archive Access tier ( optional): configurable from 90 days to 700+ days
* Deep archive access tier (optional): config. from 180 to 700+ days

## S3 encryption

### Server side encryption - default
Objects will be encrypted when arriving in the bucket

### Client side encryption

User encrypts the file before uploading into s3 bucket.


## Iam access analyzer

Ensures thatonly the intended people have access to s3 buckets

## Shared responsibility model

| AWS          | User           | 
| -------------| ------------- |
|Infrastructure| S3 versioning|
|Configuration and vulnerability analysis| bucket poolicies|
|Compliance validation|Replication setup|
||Logging and monitoring|
||Makling sure objects are in the most cost efficient storage class|
||Data encryption at rest and in transt|

## Snow family

Offline devices to perform data migrations

aws will send a physical device through the post office to perform the data transfer.

Rule of thumb: if upload / migration takes more than 1 week, 

Highly secure, portable devices to collect and process data at the `edge`, and migrate data `into and out of AWS`

* Data migration:
  * Snowcone
  * Snowball edge
  * Snowmobile
* Edge computing:
  * Snowcone
  * Snowball Edge

### Snowball edge

* Physical data transport soluction : move TB or PBs of data in or out of aws
* Alternative to moving data over the network ( and paying network fees)
* Pay per data trasnfer job
* Provide block storage and amazon S3 compatible object storage

* Snowball Edge Storage optimized
  * 80 TB of HDD or 210 nvme capacity for block volume and S3 compatible object storage
* Snowball Edge Compute Optimized 
  * 42 TB of HDD or 28TB NVMe capacity for block storage and s3 compatible object storage


Use cases: Large data clou dmigrations, Data center decommission, disaster recovery.

### Snowcone and Snowcone SSD

Small, portable computing anywhere, rugged and secure, withstands harsh environments.

* Light (4.5 pounds, 2.1 kg)
* Device used for edge computing, storage and data transfer
* Snowcone - 8 TB of HDD storage
* Snowcone SSD - 14TB of SSD storage
* Use snowcone where snowball does not fit ( space constrained environment)
* Must provide own battery/cables

Can be sent back to aws offline, or connect it to internet and use AWS Datasync to send data.

### Snowmobile

A literal `Truck`.

* Transfer Exabytes of data (1EB = 1000PBs = 1.000.000TBs)
* Each snowmobile has 100PB of capacity
* High security: temperature controlled, GPS, 24/7 video surveillance.
* Better than Snowball if you transfer more than 10 PB of Data. 

### Snow family usage process

1. Request snowball services from the aws console for delivery
2. Install the snowball client / aws OpsHub on your servers
3. Connect the snowball to your servers and copy files using the client
4. Ship back the device when you're done (goes tto the right aws facility)
5. Data will be loaded into an s3 bucket
6. Snowball is completely wiped (highest security measures)


### Use case edge computing

Second use case for edge computing

* Process data while its being created on an edge location
  * A truck on the road, a ship oin the sea, a mining station underground
* These locations may have:
  * Limited or no internet access
  * Limited or no easy access to computing power
* We setup a Snowball Edge/snowcone device to do edge computing.
  * Preprocess data
  * Machine learning at the edge
  * Transcoding media streams
* Eventually we can ship back the device to aws ( for transfering data for example)

### Summary


| Snowcone and Snowcone SSD | Snowball edge - compute | Snowball edge - storage |
| ------------- | ------------- | ------------- |
|2 CPUs, 4gb memory, wired, wireless access |104vCPUs, 416GB RAM | Up to 40 vCPUs, 80GB RAM, 80TB storage|
|8TB HDD, 14tb SSD (snowcone SSD)| 28TB NVMe or 42TB HDD storage | 104 vCPUs, 416GB RAM, 210 TB NVMe storage|
| USB-C powered or optional battery  | Optional GPU (ML and Video processing) ||
|| Storage clustering available (up to 16 nodes) ||

All can run EC2 instances and AWS Lambda functions (using AWS IOT Greengrass)

All have Long term deployment options (1 year or 3 years) - discounted pricing

### AWS OpsHub

Software that install on computer/laptop to manage Snow Family devices

* Unlocking and configuring single or clustered devices
* Transfering files
* Launching and managing instances running on snow devices
* Monitor device metrics (storage, instances on device)
* Launch compatible AWS services on devices (EC2, AWS Datasync, Network file system - NFS )

### Pricing

Pay for `device usage` and data transfer `out` of AWS

Data transfer In to aws S3 is free (0.00$ per GB)

On demand
* One time service fee per job, includes:
  * 10 days usage for Snowball edge Storage optimized 80TB
  * 15 days usage for Snowball edge Storage optimized 210TB
* Shipping days are NOT counter towards the included10 or 15 days
  
Committed Upfront
* Pay in advance monthly, 1year and 3 years of usage (Edge computing)
* Up to 62% discounted pricing

### Hybrid Cloud for Storage - Storage gateway

Aws is pushing for hybrid cloud
* Part of infrastructure on-premises
* Part of infrastructure on the cloud

This can be due to
* Long cloud migrations
* Security requirements
* Compliance requirements
* IT strategy

S3 is a proprietary storage technology (unlike EFS/NFS), so how do you expose S3 data to on-premises?

#### AWS storage gateway

Bridge on-premise data and cloud data into S3

Hybrid storage service to allow on-premises to seamlessly use the AWS Cloud

Use cases:
*  disaster recovery
*  backup and restore
*  tiered storage



---
Next section [Sec09-DBs](../Sec09-DBs/sec09-dbs.md)
