---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Deploy the core compute and database resources.
* Set up the CI/CD pipeline.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Create the RDS database (Single-AZ first) | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 3 | - Switch RDS to Multi-AZ <br> - Connect the application to MySQL and test it | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 4 | - Set up the source repository (GitHub) and AWS CodeBuild | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/codebuild/> |
| 5 | - Set up AWS CodeDeploy and AWS CodePipeline to deploy to EC2 | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/codepipeline/> |
| 6 | - Test the whole pipeline end to end | 27/11/2026 | 27/11/2026 | - |

### Week 11 Achievements

* RDS runs in Multi-AZ mode and the application servers are connected to the database.

* Built an automated CI/CD pipeline: each commit triggers a build, and the app is deployed to EC2 with rolling, zero-downtime deployments.
