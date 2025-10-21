Next Section [sec15-VPC](../sec15-VPC/sec15-157-vpc.md)

# Section 14 Cloud Monitoring

## Cloudwatch

Provides metrics for every service in aws, such as CPU utilization, NetworkIn, ...

* Metrics have timestamps
* Can create CloudWatch dashboards of metrics

#### Important Metrics

* EC2 instances: CPU utilization, Status checks, Netowrk (RAM not vailable)
  * Metrics every 5 minutes by default
  * Option for detailed monitoring (€€€): metrics every 1 minute
* EBS volumes: Disk Read/Writes 
* S3 buckets: BucketSizeBytes, NumberOfObjects, AllRequests
* Billing: Total estimated charge (only in us-east-1)
* Service Limits: how much you've been using a service api
* Custom metrics

### CloudWatch Alarms

* Used to trigger notifications for any metric
* Alarm actions
  * Auto scalling: increase or decrease EC2 instances "desired" count
  * EC2 actions: stop, terminate, reboot or recover an EC2 instance
  * SNS notifications: send a notification into an SNS Topic
* Can choose the period on which to evaluate alarm
* Alarm states: OK, INSUFFICIENT_DATA, ALARM

### Cloudwatch Logs

Collects log files

Can collect from:
* Elastic Beanstalk
* ECS
* AWS Lambda
* Cloudtrail
* Cloudwatch log agents: on EC2 machines or on-prem servers
* Route53: log of DNS queries

Enables real-time monitoring of logs

Adjustable log retention

#### How to set up:

By default no logs from EC2 instance will go to Cloudwatch

* Need to run a Cloudwatch agent on EC2 to push log files
* Make sure IAM permissions are correct
* Cloudwatch Log agent can be set up on on-prem servers too.

### EventBridge - former Cloudwatch Events

##### Schedule Cron jobs (shceudled scripts)

EX: every hour -> trigger script on lambda function

##### Event pattern
Event rules to react to a service doing something

IAM root user sign in event -> SNS topic with email notification

## CloudTrail

* Provides governance, compliance and audit for your aws Account
* Enabled by default
* Get history of events / api calls made within aws account by : Console, SDK, CLI, AWS services
* Can put logs into Cloudwatch logs or S3
* Trail can be applied to all regions (default) or single region
* If resource is deleted in AWS, investigate in CloudTrail first


## AWS X-ray

Visual analysis of apps

Advantages:
* Troubleshooting
* understand dependencies in a microservice architecture
* Pinpoint service issues
* Review request behaviour
* Find errors and exceptions
* Are we meeting time SLA? - are we answering request timely?
* Where am I being throthled? is the bottleneck 
* Identify users that are impacted

## CodeGuru

ML powered service - Automated code reviews and app performance recommendations.


* CodeGuru Reviewer
  * Automated code reviews - static code analysis
* CodeGuru Profiler
  * visibility/ recommendations about app performance during runtime (production)

## AWS Health Dashboard

Shows all regions, all services health

Historical information on each day

#### AWS Health Dashboard - Your account

Provides alerts and **remediation guidance** when aws experiences events that impact your account

---
Next Section [sec15-VPC](../sec15-VPC/sec15-157-vpc.md)
