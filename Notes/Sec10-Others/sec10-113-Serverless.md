Next lecture [here](./sec10-116-Others.md)
# Section 10 Others

## What is serverless

No need to manage servers

Just deploy code!

Just deploy functions!

Initially Serverless == Faas (Function as a service)

Pioneered by AWS Lambda but now also includes anything that is managed: "databases, messaging, storage, etc".

#### Examples:
* S3 
* DynamoDB
* Fargate

## AWS Lambda

Virtual functions - no server to manage!

* Limited by time - short executions
* Run on-demand
* Auto-scaling

### Benefits

* Pay per request + per compute time
* Integrated with entire AWS suite of services
* Event-Driven: functions get invoked by aws when needed
* Easy monitoring through AWS Cloudwatch
* Easy to get more resources per funciton (Up to 10GB of RAM)

#### Payment
More info here: https://aws.amazon.com/lambda/pricing

* Pay per calls :
  * FREE: 1,000,000 Lambda requests
  * 0.20$ per 1 million requests after
* Pay per duration:
  * FREE 400,000 GB-Seconds of compute time
    * 400,000 seconds if function is 1GB RAM
    * 3,200,000 seconds (if function is 128MB RAM)
  * 1.00$ for 600,000GB-seconds after free tier

AWS Lambda is one of the cheapest ways to run serverless so it is very popular

#### Language support:
* Node.js
* Python
* Java
* C# (.NET and Powershel)
* Golang
* Ruby
* Custom runtime api (community supported, example: Rust)


Lambda container image:
* Container image must implement the Lambda Runtime API
* ECs and Fargate is better for running Docker on AWS

---
Next lecture [here](./sec10-116-Others.md)
