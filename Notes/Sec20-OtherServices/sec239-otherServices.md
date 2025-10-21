Next lecture [here](./sec253-Migrations.md)

# Section 20 Other services

## Workspaces
Desktop as a service - provision windows or linux desktops
Great to eliminate management of on-premise VDI(VIrtual Desktop Infrastructure)

Pay as you go monthly or hourly

Minimize latency -> deploy close to users

## Appstream

Desktop app streaming service

Application streamed through web browser

### Appstream vs Workspaces
* Workspaces
  *  fully managed vdi and desktop available 
  *  Users connect to vdi and open native apps
  *  on demand and always on
*  Appstream 2.0
   *  Stream desktop app to web browser
   *  Work with any device
   *  Allow to configure instance type per application type (cpu, ram, gpu)

## IoT core

Easily connect IoT devices into aws cloud

Serverless, secure and scalable to billions of devices and trillions of messages.

## Elastic transcoder

Convert media files in S3 to other formats.

S3 -> Transcoding pipeline -> S3 output bucket -> smartphones, tables, pc, etc

Pay for time media was converting.

## App sync

Store and sync data across mobile and web apps in real time

* Uses graphQL
* Integrates with dynamoDB and Lambda
* Real time subscriptions
* Offline data synchronization
* Fine grained security
* AWS amplify can use AWS AppSync

## Amplify
Tools and services that help develop and deploy scalable full stack web + mobile apps.


Authentication, Storage, API, CI/CD, PubSub, Analytics, AI/ML predictions, Monitoring, Source code from aws , Github, etc...

## Inrastructure composer

Drag and drop infrastructure editor

Generates "Infrastructure as Code" with CloudFormation.

Configure how resources interact with each other.

Can import existing CloudFormation/SAM templates to visualize them.

## Device Farm

Fully managed

Tests web and mobile apps against desktop browsers, real mobile devices and tables.

Run tests concurrently on multiple devices

Can configure device settings "GPS, language, Wi/Fi, bluetooth"

## AWS Backup
Fully managed service to manage and **automate backups** accross aws services

* On demand and scheduled backups
* Supports PITR (Point in time recovery)
* Retention periods, lifecycle management, backup policies...

## Disaster recovery strategies

**Cheapest**: Backup and restore

Strategies:

* Backup and restore - Cheapest:
  * Data backed up into cloud
  * app not running - reason for cheapest
  * Only runs when restored
* Pilot Light - Small expensive:
  * Core functions of app in cloud
  * Running but very small size.
  * Only need to scale up to use backup
* Warm Standby - Medium expensive:
  * Full version of app in cloud at minimal size.
  * If we need to use backup just need to scale up
* Multi-site / Hot-site - Most expensive
  * Full version of app at full size
  * Ready to be used right away

## Elastic disaster recovery DRS

Quickly easily recover Physical, virtual and cloud-based servers into AWS.

Continous block-level replication for servers.

Continuous replication(seconds) into aws cloud stagin environment.
In case of disaster do a **failover** where the staging env is scaled and pushed to a production env in AWS.

After the disaster you can do a **Failback** and push the app back into on premises infrastructure.

## AWS Data sync

Move large ammount of data from on-prem to aws

Can sync to S3, EFS, FSx for windowns

Replication tasks can be scheduled, hourly, daily, etc

Replication tasks are **incremental** after first full load.


---
Next lecture [here](./sec253-Migrations.md)
