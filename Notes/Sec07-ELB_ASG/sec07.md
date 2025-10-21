Next section [Sec08-S3](../Sec08-S3/sec08-s3.md)

# Section 7 ELB ASG

## ELB - Elastic load balancer 

Load balancer forwards internet traffic to multiple servers (EC2 instances) downstream.

Can expose a single point of access (DNS) to your app.

Seamlessly handle failures of downstream instances.

Regular healthcheks on instances

Provide SSL termination (HTTPS) for your websites

High availability across Availabity zones

`ELB is a managed load balancer` 
* AWS guarantees that it will be working
* AWS takes care of upgrades, maintenece, high availability
* AWS provides only a few configuration knobs

Cheaper to setup own self managed load balancer - but will be a lot more effort.


#### Kinds of ELBs - Load Balancers

* Application Load Balancer (HTTP / HTTPS only) - Layer 7
* Network Load Balancer (ultra high performance, allows for TCP) - Layer 4
* Gateway Load Balancer - Layer 3
* Classic Load Balancer ( retired in 2023) - Layer 4 and 7

| App LB          | Network LB           | Gateway LB  |
| ------------- | ------------- |------------- |
|HTTP / HTTPS / grpc protocols| TCp / UDP protocols| Geneve protocols on IP packets | 
|Layer 7 | Layer 4 | Layer 3|
| HTTP Routing features | High performance: millionns of requests /s | Route Traffic to firewalls that you manage on EC2 instances|
| Static DNS (URL) | Static IP through Elastic IP | Intrusion detection / deep packet inspection|
|Routes traffic to downstream EC2 instances (could be other targets that EC2) | Same as ALB | Balances load into virtual appliances for security analysis ( firewall, deep packet analysis, etc.) |

## ASG - Auto scaling group

Scales the ammount of servers (ec2 instances) to match demmand.

* Ensures minimum and maximum ammount of machines
* Scales out - when increased load
* Scales in - when decreased load
* Automatically register new instances to a load balancer
* Cost `savings` as we run onluy ammount of instances needed.

#### Scaling strategies

* Manual scaling
  * Scale manually the number of instances
* Dynamic Scaling
  * Simple / Step scaling
    * CloudWatch alarm is triggered: (example CPU > 70%, then add 2 units)
    * CloudWatch alarm is triggered: (example CPU < 30% , then remove 1 instance)
  * Target Tracking Scaling
    * Example: Average ASG CPU to stay at ~40%
  * Scheduled Scaling
    * Anticipate a scaling based on known usage patterns
  * Predictive Scaling
    * Use machine learning to predict duture traffic ahead of time
    * Automatically provisions the righ number of instances
    * Useful when load has predictable time-based patterns.

---
Next section [Sec08-S3](../Sec08-S3/sec08-s3.md)
