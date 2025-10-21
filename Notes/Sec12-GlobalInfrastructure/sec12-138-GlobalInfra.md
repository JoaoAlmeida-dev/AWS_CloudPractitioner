Next section [Sec13-CloudIntegrations](../Sec13-CloudIntegrations/sec13-149-CloudIntegrations.md)

# Section 12 Global Infrastructure

## Route53

Managed DNS (Domain Name System)

Route users to the closest deployment with least latency

Great for disaster recovery strategies.

## Cloudfront

Caches content on edge locations

Improves read performance -> improves user experience.

DDOS protection

### Origins

* S3 bucket
  * Distributing files and caching them at the edge
  * Better security with `Origin Access Control (OAC)`
  * OAC is replacing Origin Access Identity (OAI)
  * CloudFront can be used as an ingress (to upload files to S3)
* Custom Origin (http)
  * App load balancer
  * Ec2 instance
  * S3 website
  * Any HTTP backen you want

### CloudFront vs S3 Cross Region replication

|Cloudfront| S3 cross region replication|
|---|---|
| Global Edge network | Must be setup for each region you want replication to happen |
| Files are cached for a TTL (maybe a day) | Files updated in near real-time |
| Great for static content that must be available `everywhere` |  Read only|
| |  Great for dynamic content that needs to be available at low-latency in `few` regions|



## S3 Transfer acceleration

Increase transfer speed by transferring the file to an AWS edge location which will then forward the data to the S3 bucket in the target region.

## AWS global accelerator

Improve global app availability and performance using the AWS global network

Use the AWS internal network to optimize the route to your app (60% improvement)

2 anycast IP are created for the application and `traffic is sent through Edge location`


## Global Accelerator vs Cloudfront

* Both use AWS Global network and edge locations around the world
* Both integrate with AWS Shield for DDoS protection

|Cloudfront|Global Accelerator|
|-|-|
|Improves performance for cacheable content (images and videos)| No caching, proxying packets at the edge to application running in one or more AWS Regions|
|Content is served at the edge| Improves performance for a wide range of apps over TCP or UDP|
|| Good for HTTP use cases that require static IP addresses|
|| Good for HTTP use cases that require deterministic, fast regional failover|

Test website - https://speedtest.globalaccelerator.aws/#/

## AWS Outposts

`Hybrid cloud` businesses that keep an on-premises infrastructure alongside a cloud ijnfrastructure

Two ways of dealing with IT systems: 
* One for the AWS cloud (using the AWS console, CLI and AWS APIs)
* One for their on-premises infrastructure

AWS will come to your on-premises location and install "server racks" with pre installed aws services.

Outpost "server racks" offer the same AWS infrastructure, services, APIs & tools to build your own apps on-premises just as in the cloud.

AWS will setup and manage "Outpost racks" within your on-premises infrastructure and you can start leveraging aws services on-prem

`You are responsible for the physical security of the Outpost Rack`

### Benefits

* Low-latency access to on-premises systems
* Locl data processing
* Data residency
* Easier migration from on-premises to the cloud
* Fully managed service

## AWS wavelength

Wavelength Zones are infrastructure deployments embedded within the telecomunication providers's datacenters at the edge of the 5g networks

Brings AWS services to the edge of the 5G networks

No additional charges or service agreements

## AWS Local Zones

Places AWs compute, storage, database and other aws services closer to end users.

Extend VPC to more locations - "Extension of an AWs region"

Example:
* AWS region: N.Virginia (us-east-1)
* AWS Local Zones: Boston, Miami, Chicago, Dallas, ...

---
Next section [Sec13-CloudIntegrations](../Sec13-CloudIntegrations/sec13-149-CloudIntegrations.md)
