Next section [Sec07-ELB_ASG](../Sec07-ELB_ASG/sec07.md)

# Section 6 EC2 instance storage


## EBS

Network drives attatched to one EC2 instance at a time.

Storage that can be persisted between EC2 instances

Can be detatched from an instance and re-attatched to another very quickly

Locked to an Availability Zone (AZ)
* Volume in us-east-1a cannot be attached to us-east-1b.
* To move volume accross, first need to snapshot it.

## AMI - Amazon Machine Image

Is like a container image, maintains 

Customization of an EC2 instance

Faster boot because all software is `pre-packaged`

Built for specific region. But can be copied between regions. 

## EC2 Image Builder

Automate the creation of VMs or Container images - EC2 AMIs

Can be run on a schedule (weekly, whenever packages are updated, etc).

Free service, only pay for resources such as ec2 instances, ami, storage, etc.

1. Creates instances;
2. Customizes the instance;
3. Creates Ami from instance;
4. Creates test instance from created AMI;
5. Runs test suite on test instance;


## EC2 Instance Store

EBS volumes are `network drives` with good but limited performance.

EC2 instance store are high-performance hardware disks attatched to EC2

* Better I/O performance
* EC2 instance store lose their storage if they are stopped (Ephemeral)
* Good for buffer / cache / scratch data / temporary content
* Risk of data loss if hardware fails

## EFS - Elastic File System

Managed NFS (network file system) that can be mounted on 100s of EC2 instances

EBS volume could be attatched to only one ec2 instance bu an EFS can be mounted and used by multiple EC2 instances

Works only with Linux EC2 instances in multi-AZ

* Highly available
* Scalable
* Expensive (3x gp2)
* Pay per use
* No capacity planning
  
### EBS vs EFS

| EBS           | EFS           |
| ------------- | ------------- |
| Can only be used by one ec2 at a time | Multiple EC2 at same time mounted on same EFS, through mount targets|
| Only one Availability zone - needs to be copied to change AZ  | Multiple Availability zones |
| Not a sync, only a copy | All in sync, shared file system |


### EFS Infrequent Access (EFS-IA)

Storage class that is cost-optimized for files not accessed every day

Up to 92% lower cost compared to EFS Standard

EFS will automaticvcally move files to EFS-IA based on last time they were accessed

Enable EFS-IA with a Lifecycle Policy

Example: move files that are not accessed for 60 days to EFS-IA

Transparent to the apps accessing EFS

## Shared responsibility model for EC2 Storage

| AWS           | USER           |
| ------------- | ------------- |
| Infrastructure | Setting up backup / snapshot procedures |
| Replication of data for EBS volumes and EFS Drives | Setting up data encryption  |
| Replacing faulty hardware| Responsibility of any data on the drives |
| Ensuring employees `cannot` access your data| Understanding the risk of using EC2 instance store | 

## FSX 

Launch 3rd party high performance file systems on AWS.

Fully managed service.

### FSX for Windows file server

Fully managed, highly reliable and scalable `Windows native` shared file system.

`Meant for Windows instances` - built on Windows File Server.

Supports SMB protocol and Windows NTFS

Integrated with Microsoft Active directory

Can be accessed from AWS or your on premise infrastructure

### FSX for Lustre

Fully managed, high performance, scalable file storage for `High Performance Computing (HPC)`.

Lustre = Linux + Cluster.

Used for Machine Learning, Analytics, Video Processing, FInancial Modeling, etc.

Scales up to 100s GB/s, millions of IOPS, sub-ms latencies.

---
Next section [Sec07-ELB_ASG](../Sec07-ELB_ASG/sec07.md)
