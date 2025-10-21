Next lecture [here](./sec11-136-Summary.md)
# Section 11 Deployments

## SSM

Helps manage EC2 and On-prem systems at scale

* Another Hybrid AWS service
* Operational insights about state of infrastructure
* `Suite of 10+ products` 

Most important features:
* Automatic patching of servers (for enhanced compliance)
* Run commands across entire fleet of servers
* Store parameter configureation with the SSM Paramenter store

Works for Linux, Windows, MacOS, Rapsberry Pi OS (Raspbian)


### How it works

1. Install SSM agent onto system
   * Installed by default on Amazon Linux AMi and Some Ubuntu AMIs
   * If instance cannot be controlled by SSM, problem is probably on SSM agent
2. Use SSM service to run commands, parch or configure servers



### Session Manager

Allows to start secure shell on EC2 and on-prem servers

* No SSH access, bastion hosts or SSH keys needed
* No port 22 needed (Better security)

* Support Linux, MacOs and Windows
* Send session log data to S3 or CloudWatch Logs


#### Parameter store

* Secure storage for configuration and secrets
* API keys, passwords, configurations
* Serverless, scalable, durable, easy SDK
* Control access permissions using IAM.
* Version tracking and (optional) encryption 

---
Next lecture [here](./sec11-136-Summary.md)
