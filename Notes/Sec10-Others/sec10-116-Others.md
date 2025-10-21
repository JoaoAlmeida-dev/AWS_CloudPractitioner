Next lecture [here](./sec10-120-Summary.md)

# Section 10 Others

## API Gateway

Fully managed service to easily create, publish, maintain, monitor and secure APIs

* Serverless and scalable
* Supports RESTful APIs and WebSocket APIs
* Supports:
  * Security
  * User authentication
  * API throthling
  * API keys
  * Monitoring

## Batch

Fully managed batch processing at any scale

Efficiently run 100,000s of computing batch jobs on aws

A batch job is a job with a start and end (opposed to continuous)

* Dynamically launches EC2 instances or SPot instances
* Provisions the right ammount of compute/memory
* Defined as `Docker images` and `run on ECS`
* Helpful for cost optimizations and focusing less on infrastructure


### Batch vs Lambda

| Batch      | Lambda      |
| ------------- | ------------- |
| No time limit| Time limit|
| Any runtime as long as it's packaged as a Docker image| Limited runtimes|
| Rely on EBS / instance store for disk space| Limited temporary disk space|
| Relies on EC2 (can be managed by AWS)| Serverless|


## Lightsail

* Virtual servers, storage, databases and networking
* Low and predictable pricing
* Simpler alternative to using EC2, RDS, ELB, EBS, Route 53...
* Great for people with little cloud experience
* Can setup notifications and monitoring of lightsail resources

Use cases:
* Simple web apps (has templated for LAMP, NGinx, MEAN, Node.js)
* Websites (Templates for WordPress, Magento, Plesk, Joomla)
* Dev/Test environment
* Has High availability but no auto-scaling, limited AWS integrations

---
Next lecture [here](./sec10-120-Summary.md)
