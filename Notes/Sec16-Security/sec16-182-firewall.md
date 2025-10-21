Next lecture [here](./sec16-185-encryption.md)


# Section 16 Security

## AWS network firewall

* Protect entire VPC
* Protection from Layer 3 to Layer 7 
* Can inspect any direction
  * VPC to VPC traffic
  * Outbound to internet
  * Inbound from Internet
  * To / from Direct connect & site-to-site VPN

### AWS firewall manager

Manage security rules in all accounts of aws 

Security policy:
* VPC security groups for EC2 , app Load balancer, etc...
* WAF rules
* AWS Shield advanced
* AWS Network Firewall

Rules are applied to new resources as they are created (good for compliance) accross all and future accounts in organization


## Pen testing on AWS Cloud

AWS customers are welcome to security assessment or penetration tests against their AWS Infrastructure without prior approval for 8 services:

* No authorization required:
  * Amazon EC2 instances NAT Gateways and Elastic Load Balancers
  * Amazon RDS
  * Amazon CloudFront
  * Amazon Aurora
  * Amazon Api Gateways
  * AWS Lambda and Lambda Edge Functions
  * Amazon Lightsail resources
  * Amazon Elastic Beanstalk environments

* Prohibited activites - Attacks:
  * DNS zone walking via Amazon Route 53 Hosted Zones
  *  Denial of Service (DoS), Distributed Denial of Service (DDoS), Simulated DoS, Simulated DDoS
  *  Port flooding
  *  Protocol flooding
  *  Request flooding (login request flooding, API request flooding)


---
Next lecture [here](./sec16-185-encryption.md)
