---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Review and finalize the features of the CoupleLife AI project (formerly LoveSpot).
* Design the architecture, deploy the system on AWS and set up CI/CD.
* Set up monitoring, run security checks and optimize costs.
* Finish the documentation and the final presentation slides.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Review the source code and features of the LoveSpot project <br> - Identify database requirements and connection settings | 23/11/2026 | 23/11/2026 | - |
| 3 | - Research options for packaging and deploying the application <br> - Create a trial RDS database (Single-AZ) | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 4 | - Finalize the CoupleLife AI features <br> - Connect the application to MySQL on RDS and test | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 5 | - Design and adjust the AWS architecture <br> - Switch RDS to Multi-AZ | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 6 | - Prepare the cost estimate <br> - Deploy the system on AWS (EC2, RDS) <br> - Create CloudWatch alarms and a monitoring dashboard (CPU, requests, DB connections, 4xx/5xx errors) with email alerts through SNS | 27/11/2026 | 27/11/2026 | <https://calculator.aws/> <br> <https://docs.aws.amazon.com/cloudwatch/> |
| 7 | - Set up GitHub, AWS CodeBuild, CodeDeploy and CodePipeline to deploy to EC2 <br> - Test the pipeline and the whole system end to end <br> - Review security with Trusted Advisor and GuardDuty; add WAF rules against SQL injection and XSS; review IAM roles | 28/11/2026 | 28/11/2026 | <https://docs.aws.amazon.com/codepipeline/> <br> <https://docs.aws.amazon.com/guardduty/> |
| Sun | - Remove unused resources and downsize the dev instances from t3.medium to t3.micro to cut costs <br> - Finish the architecture diagram, Proposal, Workshop and Project Summary <br> - Write the runbook, the redeployment guide and the cost report <br> - Prepare the final slides: architecture, challenges and lessons learned | 29/11/2026 | 29/11/2026 | - |

### Week 11 Achievements

* Completed the main features of CoupleLife AI.

* Ran RDS in Multi-AZ mode, with the application servers connected to the database.

* Built an automated CI/CD pipeline: every commit triggers a build and the application is deployed to EC2 with a rolling deployment, without downtime.

* Built a CloudWatch dashboard with email alerts through SNS; added WAF rules and reviewed the IAM roles.

* Reduced costs by removing unused resources and downsizing the dev instances.

* Completed the documentation (architecture diagram, Proposal, Workshop, Project Summary, runbook, cost report) and the final slides.

### Challenges and Lessons Learned

* Lessons learned about cold starts and health check configuration.