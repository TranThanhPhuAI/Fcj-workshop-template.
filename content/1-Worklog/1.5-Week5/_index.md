---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Learn about Amazon RDS and how to store data on AWS.
* Understand how to create and manage a MySQL database on RDS.
* Practice connecting to, querying, and backing up data on RDS.
* Learn how to secure and monitor database activity.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| Mon | - Learn about Amazon RDS and how it works. <br> - Learn about the database engines: <br>&emsp; + MySQL. <br>&emsp; + PostgreSQL. <br>&emsp; + MariaDB. <br> - Learn about DB instances and how to manage databases on RDS. | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | - Learn how to create an RDS database on AWS. <br> - Learn about DB Subnet Groups and Security Groups for RDS. <br> - **Hands-on:** <br>&emsp; + Create an RDS MySQL database. <br>&emsp; + Configure the database settings. <br>&emsp; + Check the RDS status after creation. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Learn how to connect to RDS MySQL. <br> - Learn about the database endpoint and port. <br> - **Hands-on:** <br>&emsp; + Connect from EC2 to RDS. <br>&emsp; + Create a database and a table. <br>&emsp; + Run SQL statements to insert and view data. | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Learn how to back up data on RDS. <br>&emsp; + Automated Backup. <br>&emsp; + Manual Snapshot. <br> - **Hands-on:** <br>&emsp; + Create a snapshot of the database. <br>&emsp; + Check the backups. <br> - Learn how to restore data from a snapshot. | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | - Learn how to manage and monitor RDS. <br> - **Hands-on:** <br>&emsp; + Check the metrics in CloudWatch. <br>&emsp; + View the logs and the database status. <br>&emsp; + Re-test the connection and MySQL queries. <br>&emsp; + Delete resources that are no longer in use. <br> - Summarize what was learned during the week. | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements

* Understood that Amazon RDS is a managed relational database service on AWS that reduces the manual work of installing and managing databases.

* Learned about some popular database engines on RDS:
  * MySQL: a relational database commonly used in web applications.
  * PostgreSQL: a database management system with many advanced features.
  * MariaDB: a database management system compatible with MySQL.

* Learned how to create and configure RDS MySQL:
  * Created a DB instance and chose a suitable configuration.
  * Used a DB Subnet Group to define the network for the database.
  * Configured a Security Group to allow connections to RDS.
  * Checked the database status after creation.

* Practiced connecting to and using RDS MySQL:
  * Connected from EC2 to RDS through the endpoint and port.
  * Created a database and a table to store data.
  * Used basic SQL statements such as CREATE, INSERT, and SELECT.
  * Verified the data after inserting it into the database.

* Learned how to back up and restore data on RDS:
  * Automated Backup: automatically backs up data according to the configuration.
  * Manual Snapshot: creates a manual backup when needed.
  * Learned to use a snapshot to restore a database.

* Learned how to monitor database activity:
  * Checked the DB instance status in the AWS Console.
  * Monitored CPU, storage space, and the number of connections.
  * Viewed logs to find the cause when the database runs into errors.
  * Checked connectivity and the ability to query data.

* Gained a better understanding of how AWS services work together:
  * EC2 runs the application and connects to the database.
  * RDS stores and manages the data.
  * VPC and Security Groups control connectivity between resources.

* Learned how to check for and delete unused resources after finishing a lab to avoid unnecessary AWS costs.