Next Section [Sec16-Security](../Sec16-Security/sec16-180-responsibility_model.md)

# Section 15 VPC - Virtual Private Cloud

* Private network to deploy resources
* Linked to specific region

#### Subnets

Allow partition of network inside VPC

* Public subnet
  * Acessible from the internet
* Private subnet
  * `Not` accessible from the internet

Access to internet and between VPCs `Route tables` are used

#### IGP - Internet Gateways

Helps VPC connect to the internet
Public subnets have a route to the internet gateway


`NAT Gateways` (AWS managed) & `NAT Instances` (self managed) allow instances in private subnets to access the internet while remaining private


## VPC flow logs

Capture information about ip traffic

* VPC flow logs
* Subnet flow logs
* Elastic Network flow logs

Helps monitor and troubleshoot connectivity issues


## VPC peering

Connect two VPCs privately using AWS Network
(make them behave as if they were on same network)

VPC peering ocnnection is `not` transitive (must be established for each VPC that need to comunicate to one another)

## VPC Endpoint

Endpoints allow connection to aws services using private network instead of www public network

* Enhanced security
* Lower latency

VPC endpoint gateway : Only S3 and DynamoDB
VPC endpoint interface : The remaining services

## PrivateLink

Secure and scalable way to expose  service to 1000s of VPCs

Does not require VPC peering, internet gateway, NAT, route tables...

Requires network load balancer (service VPC) and ENI (Customer VPC)


## Site to Site VPN & Direct Connect

### Site to Site VPN

* Connect on prem VPN to AWS
* Connection is auto encrypt
* Goes over public internet

### Direct Connect

* Establish a physical connection between on prem and aws
* Connection is private, secure and fast
* Goes over private network
* Takes at least a month to setup

## AWS client VPN

Connect from personal computer using OpenVPN to a private network on AWS and On-prem.

Allow to connect to EC2 instances over a private IP (just as if we were in the private VPC network)

* Goes over public internet

## Transit Gateway

Transitive peering between thousands of VPC and on-prem, hub-and-spoke (star) connection

* One single gateway to provide this functionality
* Works with Direct conect Gateway, VPC connections


## Summary
|Service|Description|
|--|--|
| VPC| Virtual private cloud|
| Subnets| tied to AZ network partition of the VPC|
| Internet gateway| at VPC level, provide Internet Access|
| Nat gateway/ instances| give internet access to private subnets|
| NACL (Network acl)| Stateless, subnet rules for inbound and outbound|
| Security groups| stateful, operate at EC2 or ENI level|
| VPC peering| connect two VPC with non overlapping IP ranges|
| Elastic IP| Fixed public IPV4, ongoing cost, even if not in use|
| VPC Endpoints| provide private access to AWS Services within VPC|
| PrivateLink| Privately connect to a service in a 3rd party VPC|
| VPC Flow logs| network traffic logs|
| Site to Site VPN| VPN over public internet between on prem DC and AWS|
| Client VPN| OpenVPN connection from computer into VPC|
| Direct connect| direct private connection to AWS|
| Transit Gateway| Connect thousands of VPC and on prem networks together|


---
Next Section [Sec16-Security](../Sec16-Security/sec16-180-responsibility_model.md)

