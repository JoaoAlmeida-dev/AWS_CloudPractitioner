Next lecture [here](./responsibility_model.md)


# Section 5 EC2

### On-demand 
linux or windows - pay by second
other OS - pay by hour

* Highest cost - no upfront payment
* No long-term commitment
---
### Reserved Instance

* Up to 72% discount.
* Reserve specific instance atributes (Instance Type, Region, Tenancy, OS)
* Reservation Period - 1 year (+ discount) or 3 yers(++ discount).
* Payment options - No upfront (+), Partial Upfront (++), All upfront (+++)
* Reserved instance's Scope - Regional or Zonal (Reserve capacity in AZ)
* Reccomended for steady-state usage applications (think database).

#### Convertible Reserved instance
* Can change the EC2 instance type, instance family, OS, scope and tenancy.
* More flexibility -> up to 66% discount.

---
### Savings plans

* Discount based on long-term usage (up to 72% - same as RI)
* Commit to a certain type of usage ($10/hour for 1 or 3 years)
* Usage beyond EC2 Savings plans is billed at the On-Demand price.
* Locked to specific instnce family and AWS region (e.g., M5 in us-east-1)

Flexible across:
* Instance size (e.g. m5.xlarge, m5.2xlarge)
* OS (e.g. Linux, windows)
* Tenancy ( Host, Dedicated, Default)


---
### Spot instances
short workload

* Discount up to 90%
* Can lose instance at any point of time if `Max price < current spot price`

* Is the most `cost effective` instance in aws.

Usefull for workloads that are resistant to failure:
* Batch jobs
* Data analysis
* Image processing
* Any distributed workloads
* Workloads with a flexible start and end time.
  
`Not` suitable for critical jobs or databases. 

---
### Dedicated host

Physical server with EC2 instance capacity fully dedicated to your use.

Purchasing options:
* On-Demand - payp er second for active Dedicated host
* Reserved - 1 pr 3 years (No upfront, partial upfront or all upfront).

`The most expensive` option.

Usefull for :
* Software that has complex licensing model (BYOL - Bring your own license)
* Company with strong regulatory or comliance needs.

---
### Dedicated instances

Instances run on hardware that's dedicated to you.

May share hardware with other instances in same account.

No control over instance placement (can move hardware after stop/start )

---
### Capacity reservations

Reserve On-Demand instances capacity in a spceific AZ for any duration.

Always have access to EC2 capacity when need it.

`No time commitment` (create/cancel at any time), `no billing discounts`.

Combine with Regional Reserved Instances and Savings Plans to benefit from biling discounts.

Charged at On-Demand rate whether instances are run or not.

`Suitable` for short term workloads 

---

Next lecture [here](./responsibility_model.md)
