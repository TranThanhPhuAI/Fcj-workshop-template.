---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Attend the AWS Cloud & AI Day Hanoi Watch Party in Ho Chi Minh City to learn more about Cloud and AI technologies.
* Learn about Amazon VPC and how to build a private network on AWS.
* Understand how Subnets, Internet Gateways, and Route Tables work.
* Practice configuring a VPC network and testing connectivity to EC2.
* Learn how to secure the network with Security Groups and Network ACLs.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| Mon | - Attend the AWS Cloud & AI Day Hanoi Watch Party in Ho Chi Minh City. <br> - Follow the sessions on Cloud and AI on AWS. <br> - Learn more about real-world applications of AWS. | 28/09/2026 | 28/09/2026 | - |
| Tue | - Learn about Amazon VPC and its basic components: <br>&emsp; + CIDR Block. <br>&emsp; + Public Subnet and Private Subnet. <br> - **Hands-on:** <br>&emsp; + Create a VPC on AWS. <br>&emsp; + Create Subnets for the VPC. | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Learn about Internet Gateways and Route Tables. <br> - Learn how to connect a VPC to the Internet. <br> - **Hands-on:** <br>&emsp; + Create an Internet Gateway and attach it to the VPC. <br>&emsp; + Create a Route Table and configure routing for the Public Subnet. | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Learn about Security Groups and Network ACLs. <br> - Distinguish between Inbound Rules and Outbound Rules. <br> - **Hands-on:** <br>&emsp; + Configure a Security Group for EC2 in the VPC. <br>&emsp; + Test the SSH connection to EC2. <br>&emsp; + Learn how to configure a Network ACL. | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | - Learn more about Private Subnets and NAT Gateways. <br> - **Hands-on:** <br>&emsp; + Review the VPC, Subnets, and Route Tables. <br>&emsp; + Check the network connectivity of EC2. <br>&emsp; + View the network diagram using the VPC Resource Map. <br> - Summarize the content learned and delete unused resources. | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 3 Achievements

* Attended the AWS Cloud & AI Day Hanoi Watch Party in Ho Chi Minh City:
  * Had the chance to learn more about Cloud and AI technologies on AWS.
  * Learned about several real-world applications of AWS.

* Understood that Amazon VPC is a service that lets you create and manage a private network on AWS.

* Grasped the basic components of a VPC:
  * CIDR Block: defines the IP address range of the network.
  * Public Subnet: a subnet that can route directly to the Internet through an Internet Gateway.
  * Private Subnet: a subnet with no direct route to an Internet Gateway.
  * Internet Gateway: allows properly configured resources to connect to the Internet.
  * Route Table: manages the routing of network traffic.

* Learned and practiced configuring a VPC:
  * Created a VPC with a CIDR Block.
  * Created a Public Subnet and a Private Subnet.
  * Created an Internet Gateway and attached it to the VPC.
  * Configured a Route Table for the Public Subnet.

* Gained a better understanding of how to manage the network connectivity of EC2:
  * Configured a Security Group for EC2.
  * Tested the SSH connection.
  * Checked the IP address and Internet connectivity of EC2.

* Learned about network security on AWS:
  * Security Group: controls traffic to and from resources.
  * Network ACL: controls traffic at the subnet level.
  * Distinguished how Security Groups and Network ACLs work.

* Learned how a NAT Gateway works, allowing resources in a Private Subnet to reach the Internet without accepting direct inbound connections from it.

* Learned to use the VPC Resource Map to view network components and review the VPC configuration.

* Gained a better understanding of how to combine a VPC, Subnets, and EC2 to build a network environment on AWS.