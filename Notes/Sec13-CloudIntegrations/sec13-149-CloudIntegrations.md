Next section [sec14-CloudMonitoring](../sec14-CloudMonitoring/sec14-157-Cloudwatch.md)

# Section 13 Cloud integrations

## Global integration

### SQS
* Oldest AWS service
* Fully managed service, use to decouple apps
* Scales from 1 message/s to 10000 msg/s
* Default retention of msg: 4 days, max of 14 days
* No limit to # of msg in queue
* `Msgs are deleted after being read by consumers`
* Consumers share work to read msgs and scale `horizontally`

Has `FIFO` option - FIFO = first in first out


### Kinesis

`Real time big data streaming`

* Managed service to collect, process and analyze real-time streaming data at any scale

Not for exam but good to know:
* Kinesis Data Streams : low latency streaming to ingest data from hundresds of thousands of sources
* Kinesis Data Firehose: load streams into S3, RedShift, ElasticSearch, etc...
* Kinesis DAta Analytics: perform real-time analytics on streams with SQL
* Kinesis Video Streams: monitor real-time video strams for analytics or ML

### SNS

Simple Notification Service

Has a mqtt like structure : Publishers and Subscribers

* Event Publishers only send messages to one SNS Topic
* Unlimited Event Subscribers can listen to the SNS topic notifications.
* Each subscribers ge ts all messages
* Up to 12,500,00 subscriptions per topic, 10,000 topics limit

### Amazon MQ


SQS and SNS are "cloud-native"

May not want to reengineer already implemented solution, 

Managed message broker service for `Rabbit MQ` and `ActiveMQ`

* Amazon MQ doesn't "scale" as much as SQS / SNS
* Runs on servers (runs server failure risks), can run in Multi-az with failover
* Has both queue feature (~SQS) and topic features (~SNS)

---
Next section [sec14-CloudMonitoring](../sec14-CloudMonitoring/sec14-157-Cloudwatch.md)
