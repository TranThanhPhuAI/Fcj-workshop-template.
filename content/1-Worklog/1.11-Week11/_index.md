---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Design and finalize the AWS architecture for the CoupleLife AI project (formerly LoveSpot).
* Estimate, verify, and optimize the system's operating costs.
* Complete the architecture diagram and documentation for the final report.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Review CoupleLife AI features to identify the components to deploy <br> - List requirements for performance, availability, security, and budget | 23/11/2026 | 23/11/2026 | - |
| 3 | - Sketch the overall architecture: VPC, public/private subnets, ALB, EC2, RDS, S3 <br> - Compare deployment options (EC2, ECS, Lambda) in terms of cost and complexity | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| 4 | - Finalize the architecture across 2 Availability Zones with RDS Multi-AZ <br> - Add CloudFront, WAF, Route 53, IAM, and CloudWatch to the diagram <br> - Draw the detailed architecture diagram | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/vpc/> <br> <https://docs.aws.amazon.com/rds/> |
| 5 | - Build a cost estimate for each service using the AWS Pricing Calculator <br> - Prepare 2 scenarios: dev environment and production environment <br> - Compare On-Demand with Reserved Instances / Savings Plans | 26/11/2026 | 26/11/2026 | <https://calculator.aws/> |
| 6 | - Track actual costs with Cost Explorer and compare them with the estimate <br> - Identify resources incurring unnecessary costs <br> - Set up AWS Budgets with alerts when spending exceeds thresholds | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/cost-management/> |
| 7 | - Adjust the architecture to reduce costs: downsize the dev instance, apply S3 lifecycle policies, shorten log retention <br> - Update the cost estimate after optimization <br> - Evaluate the architecture against the 6 Well-Architected pillars | 28/11/2026 | 28/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| CN | - Finalize the architecture diagram, Proposal, and Project Summary <br> - Write the cost report (estimate, actual, optimization options) <br> - Prepare the architecture and cost sections of the final presentation slides | 29/11/2026 | 29/11/2026 | - |

### Week 11 Achievements

* Completed the final AWS architecture diagram, covering networking, application, database, content delivery, and security components.

* Produced a detailed cost estimate for each service, for both the dev and production environments.

* Set up AWS Budgets with alerts for when costs exceed thresholds, and reconciled actual costs against the estimate.

* Reduced monthly costs by downsizing the dev instance, applying S3 lifecycle policies, and shortening log retention.

* Completed the cost report, Proposal, Project Summary, and the architecture and cost sections of the final slides.

### Challenges and Lessons Learned

* Actual costs differed from the initial estimate because of overlooked extras such as NAT Gateway, outbound data transfer, and log storage. Lesson: include hidden costs when building an estimate.
* Choosing between deployment options requires balancing cost, operational complexity, and the project's real needs.