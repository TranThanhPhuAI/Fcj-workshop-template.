---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Learn about Amazon CloudWatch and how to monitor resources on AWS.
* Understand how to use CloudWatch Metrics and Logs to track system activity.
* Practice creating CloudWatch alarms that alert you when the system runs into problems.
* Learn how to create a dashboard to track system metrics.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Learn about Amazon CloudWatch and how it works. <br> - Learn the basic components: <br>&emsp; + CloudWatch Metrics. <br>&emsp; + CloudWatch Logs. <br>&emsp; + CloudWatch Alarms. <br> - Learn how to use CloudWatch to monitor AWS resources. | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn how to track metrics in CloudWatch. <br> - **Hands-on:** <br>&emsp; + View the CPU utilization of EC2. <br>&emsp; + Check Network In and Network Out. <br>&emsp; + View the charts and activity metrics of EC2. | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn about CloudWatch Logs and Logs Insights. <br> - **Hands-on:** <br>&emsp; + View log groups and log streams. <br>&emsp; + Use Logs Insights to search logs. <br>&emsp; + Filter logs that contain ERROR and WARN. <br> - Learn how to use logs to troubleshoot system errors. | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn about CloudWatch Alarms and Amazon SNS. <br> - **Hands-on:** <br>&emsp; + Create a CloudWatch alarm for EC2 CPU. <br>&emsp; + Set the alarm threshold. <br>&emsp; + Configure SNS to send notifications by email. <br>&emsp; + Check the alarm status. | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn how to create a CloudWatch dashboard. <br> - **Hands-on:** <br>&emsp; + Create a dashboard to monitor the system. <br>&emsp; + Add CPU and network charts to the dashboard. <br>&emsp; + Check the metrics and the alarms that were created. <br> - Summarize what was learned and clean up unused resources. | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 8 Achievements

* Understood that Amazon CloudWatch is a service that tracks the activity and performance of resources on AWS.

* Grasped the basic components of CloudWatch:
  * Metrics: the measurements used to track system performance.
  * Logs: store information and events that occur during operation.
  * Alarms: set up alerts when a metric crosses a threshold.
  * Dashboard: displays metrics and charts in a single view.

* Learned how to use CloudWatch Metrics to monitor EC2:
  * CPU Utilization: tracks CPU usage.
  * Network In: tracks incoming network data.
  * Network Out: tracks outgoing network data.
  * Viewed charts to check EC2 activity over time.

* Learned and practiced using CloudWatch Logs:
  * Viewed log groups and log streams.
  * Used Logs Insights to search for information.
  * Filtered logs that contain ERROR or WARN.
  * Understood how to use logs to find the cause when an application runs into errors.

* Learned how to create and configure CloudWatch alarms:
  * Chose the metric to monitor.
  * Set an alarm threshold for CPU.
  * Configured the period and the conditions that trigger the alarm.
  * Checked the OK, ALARM, and INSUFFICIENT_DATA states.

* Learned how to use Amazon SNS to receive notifications:
  * Created an SNS topic.
  * Added an email address to receive notifications.
  * Confirmed the email subscription.
  * Connected SNS to a CloudWatch alarm.

* Practiced creating a CloudWatch dashboard:
  * Created a new dashboard.
  * Added CPU and network charts.
  * Arranged the charts to make them easy to follow.
  * Checked the system's activity metrics in a single view.

* Gained a better understanding of how to use CloudWatch to monitor and detect problems in an AWS system:
  * Detected when CPU usage is too high.
  * Tracked the operating status of resources.
  * Checked logs when errors occurred.
  * Received notifications when the system crossed the thresholds that were set.

* Learned how to check for and delete alarms, dashboards, and other unused resources after finishing a lab to avoid unnecessary costs.