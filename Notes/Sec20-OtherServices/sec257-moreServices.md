Next section [Sec21-Architecting](../Sec21-Architecting/sec261-WellArchFramework.md)

# Section 20 Other services

## FIS - AWS Fault Injection Simulator

* Fully managed service running fault injection experiments on aws resources
* Based on **Chaos engineering** - stressing application by creating disruptive events (e.g. sudden increase in CPU or Memory), observing how the system responds and implementing improvements.
* Helps uncover hidden bugs and performance bottlenecks
* Supports following aws services: EC2, ECS, EKS, RDS...
* Use pre-built templated that generate desired disruptions

## Step functions

* Build serverless visual workflow to orchestrate Lambda functions
* Features, sequence, parallel, conditions, timeouts, error handling,...
* Can integrate with EC2, ECS, On-premises servers, API Gateway, SQS queues, etc.
* Possibility of implementing human approval feature
* Use cases: order fulfilment, data processing, web apps, any workflow

## Ground station

* Fully managed service that lets you control satellite communications, process data and scale your satellite operations
* Provides a global network of satellite ground stations near AWS regions
* Allows you to download satellite data to AWS VPC within seconds
* Send satellite data to S3 or EC2 instance.
* Use cases: weather forecasting, surface imageing, communications, video broadcasts.


## Pinpoint

* Scaable 2-way marketing comms service
* Supports email,SMS,push,voice, and in-app messaging
* Ability to segment and personalize messages with the right content to customers
* Possibility to **receive** replies
* Scales to billions of messages per day
* Use cases, run campaigns by sending marketing bulk transactional SMS messages
* versis AWS SNS or AWS SES
  * In SNS and SES you manage each msg audience, content and delivery schedule
  * In Pinpoint you create message templates, delivery schedules, highly targeted segments and full campaigns

---
Next section [Sec21-Architecting](../Sec21-Architecting/sec261-WellArchFramework.md)
