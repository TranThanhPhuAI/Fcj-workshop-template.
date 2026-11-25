---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Draw the high-level (HLD) and low-level (LLD) designs, following the Well-Architected Framework.
* Estimate the total cost of ownership (TCO).
* Build the network foundation: VPC, subnets and basic security.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Gather the requirements and draw the data flow diagrams | 16/11/2026 | 16/11/2026 | - |
| 3 | - Estimate the cost with the AWS Pricing Calculator <br> - Check the design against the 5 Well-Architected pillars | 17/11/2026 | 17/11/2026 | <https://calculator.aws/> |
| 4 | - Write IaC (Terraform/CloudFormation) for the VPC, subnets, NAT Gateway and route tables | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/cloudformation/> |
| 5 | - Create the Security Groups for the bastion, application and database tiers | 19/11/2026 | 19/11/2026 | - |
| 6 | - Review the network setup and update the architecture documents | 20/11/2026 | 20/11/2026 | - |

### Week 10 Achievements

* Finished the architecture: a single-AZ design to keep it simple, RDS MySQL with Multi-AZ, and S3 for static files and backups.

* Made a first cost estimate, using Spot Instances for dev and Savings Plans for prod.

* Built the VPC with public and private subnets using IaC.

* Applied least privilege to the Security Groups of each tier.
