Next lecture [here](./sec09-dbsummary.md)


# Section 9 DBs

## Aurora vs RDS

### RDS - Relational Database service

Managed DB service for DB which use SQL language

Supports: Postgres, MySQL, MariaDB, Oracle, Microsoft SQL, IBM DB2, Aurora (aws proprietary DB)

* Automated provisioning and OS patching
* Continuous backups + restores
* Monitoring dashboards
* Read replicas for improved read performance
* Multi AZ sertup for disaster
* Maintenece windows for upgrades
* Scaling capabilities
* Storage backed by EBS

### Aurora
Proprietary database service offered by aws

Automatically grows in sizes of 10GB, up to 128TB

Costs 20% more than RDS but is more efficient


#### Amazon aurora serverless 

* Automated database instantiation and auto-scaling based on usage
* PostgreSQL and MySQL are both supported
* No capacity planning
* Least management overhead
* Pay per second, can be more cost-effective
Good for infrequent, intermittent or upredictable workloads

### RDS Deployment

#### Read Replicas

Replicates the main DB to distribute workload caused from db reads.

* Scale the read workload of your DB
* Can create uo to `15` replicas
* Data is only written to main DB 

#### Multi-AZ

* Failover in case of AZ outage
* Data is only written to the main database
* Can only have 1 other AZ as failover

#### Multi-region

Multiple replicas in multiple regions

Apps read from local region replica but only write to original replica/instance. (cross-region write)

* Replication cost for cross region replica
* Local performance
* Disaster recovery

## Elasticache

Managed Redis or Memcached

Provides a managed cache for reducing database calls.
If apps are making same queries multiple times, a cache helps improve performance by caching results

Caches are in-memory databases with high performance, low latency.

AWS takes care of OS maintenence/patching, optimizations, setup, configuration, monitoring, failure recovery and backups.

## DynamoDB

* Fully managed across 3 AZ 
* No-SQL database
* Serverless database - no instance types need to be choosen
* Millions of requests/sec, trillions of rows, 100s of tb storage
* Fast and consistent
* Single digit millisecond latency  - low latency retrieval
* Integrated with IAM for security, authorization and administration
* Low cost and auto-scaling capabilities
* Standart and Infrequent access (IA) table class

No sql db -> Key/value database 

### DAX - DynamoDb accelerator

Like Elasticache but specific for DynamoDB

* Cache for DynamoDB
* Promises 10x performance improvement.
* Secure, highly scalable, highly available
* Only for DynamoDB

### Global tables

Makes dynamoDb accessible to all regions with `low latency`

2-way replicas - replicas across regions maintain read and write sync in real time 

Example, main db is on us-east-1 and we have replica in eu-west-3, users in us will read from us main replica while users in France will read from eu replica.

`Active-Active` replication (read/write to any AWS region)


## Redshift

Based on PostgreSQL but not used for OLTP - Online transaction processing

Instead it is OLAP - Online analytical processing (Analytics and Data warehousing)

* Loads data once every hour
* 10x performance than other warehouses
* Scales to PBs of data
* Columnar storage of data (instead of row based)
* Massive parallel query execution (MPP) highly available
* Pay as you go on instances provisioned
* Has SQL interface
* Integrated with BI tools (AWS Quicksight, Tableau, etc)

### Redshift serverless

Automatically provisions and scales data warehouse capacity

Run analytics workloads without managing infrastructure 

Pay what you use 

Use cases: Reporting, Dashboards, Real time analytics.

## EMR 

Elastic Map Reduce - helps creating Hadoop Clusters (Big data)

* Analyze and process big data
* An EMR cluster can be made of 100s of EC2 that will colaborate to analyze the data.
* Also supports: Spark, HBase, Presto, Flink.
* EMR takes care of provisioning all the ec2 instances and configures them to work together.
* Auto-scaling and integrated with Spot-Instances
* Use cases: data processing, machine learning, web indexing, big data, ...

## Athena

* Serverless query to perform analytics on S3 files.
* Uses standart SQL 
* Supports cSV, JSON, ORC, AVRO, Parquet, ...
* 5$ per TB of data scanned
* Use compressed or columnar data (cost-saving  - less scans)

## Quicksight

Serverless ML-powered business intelligence service to create interactive dashboards

Fast, auto scallable, embeddable, with per-session pricing

Integrated with RDS, Aurora, Athena, Redshift, S3

## DocumentDB

Aurora is AWS implementation for PostgreSQL, MySQL, ...

DocumentDB is the AWS implementation for `MongoDB` (no-sql)

* MongoDB -> store, query and index JSON data
* Similar "deployment concepts" to Aurora
* Fully managed, Highly available accross 3 AZs
* Storage auto grows in increments of 10GB
* Automatically scales to workloads with millions requests/sec

## Neptune

Fully managed Graph DB

Highly available across 3 AZ, with up to 15 read replicas

Can store billions of relations and query qith milliseconds latency

* EX: Social network DB
  * Users have friends
  * Posts have comments
  * Comments have likes
  * Users share and like posts

Great for knowledge graphs (Wikipedia), fraud detection, recommendation systems, social networking.

## Timestream

Fully managed serverless `time series` database.

* Auto scaling up/down to adjust capacity
* Store and analyze `trillions` of events per day
* 1000s faster & 1/10th cost of relational DBs
* Built in time series analytics functions (helps pattern identification, near real time)

## QLDB - Quantum Ledger DB

A  `Central authority` ledger database .

* Fully managed, Serverless, High available, Replication across 3 AZs
* Used to review history of all changes made to data over time.
* `Immutable` system: no entry can be removed or modified, cryptografically verifiable.

Db has a journal with sequence of modifications. 
On each modification a hash is created from the sequence.

* 2-3x better performance than common ledger frameworks.
* Modify data using SQL.


## Amazon Managed blockchain

Build apps where multiple parties execute transactions without the need for a trusted, central authority.

* Join public blockchain networks
* Or Create private network 

Compatible with:
* Hyperledger fabric
* Ethereum

`Decentralized authority`

## AWS Glue

* Managed `extract, transform, and load` (ETL) service.
* Useful to prepare and transform data for analytics
* Fully serverless service

Extracts the data from S3, glue uses a script to transform data and then data can be loaded for example into a Redshift db  for analysing.


### Glue data catalog

Catalog of dataset within AWS

Has reference of everything: column names, field names, types, 

Can be used by services such as Athena, Redshift, EMR to discover datasets and discover schemas for them.

## DMS - Database Migration Service

Migrates data from one DB to another.

Source DB -> EC2 instance running DMS -> target DB

Quickly and securely migrate databases to AWS, resilient, self healing.

The source database remains available during migration.


Supports:
* `Homogenous` migrations ex: Oracle to Oracle.
* `Heterogeneous` migrations ex: Microsoft SQL Server to Aurora.


---
Next lecture [here](./sec09-dbsummary.md)
