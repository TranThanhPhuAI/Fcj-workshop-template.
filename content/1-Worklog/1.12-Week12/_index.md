---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

* Set up the monitoring dashboard and run security checks.
* Finish the documentation, the optimizations and the presentation slides.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Create CloudWatch alarms and a monitoring dashboard <br> - Review security with Trusted Advisor and GuardDuty <br> - Remove unused resources to cut costs <br> - Write the runbook and the redeployment guide <br> - Prepare the final slides: architecture, challenges and lessons learned | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> <br> <https://docs.aws.amazon.com/guardduty/> |

### Week 12 Achievements

* Built a CloudWatch dashboard (CPU, requests, DB connections, 4xx/5xx errors) with email alerts through SNS.

* Added WAF rules against SQL injection and XSS, and reviewed the IAM roles.

* Downsized the dev instances from t3.medium to t3.micro after a 2-week trial.

* Completed the documentation: architecture diagram, redeployment guide and cost report.

* Lessons learned about cold starts and health check configuration.
