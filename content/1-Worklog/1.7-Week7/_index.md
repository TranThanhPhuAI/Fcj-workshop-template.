---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Learn about Amazon DynamoDB and how to store NoSQL data on AWS.
* Understand how to create and manage tables in DynamoDB.
* Practice adding, updating, deleting, and querying data.
* Learn how to connect DynamoDB with AWS Lambda to build serverless applications.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Learn about Amazon DynamoDB and how it works. <br> - Distinguish between SQL and NoSQL databases. <br> - Learn the basic components: <br>&emsp; + Tables and Items. <br>&emsp; + Attributes. <br>&emsp; + Partition Key and Sort Key. | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn how to create a table in DynamoDB. <br> - Learn about the Read/Write Capacity modes. <br> - **Hands-on:** <br>&emsp; + Create a table in DynamoDB. <br>&emsp; + Set up the Partition Key. <br>&emsp; + Add data to the table. | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn how to manage and query data in DynamoDB. <br> - **Hands-on:** <br>&emsp; + Add and update items. <br>&emsp; + Use Query and Scan to retrieve data. <br>&emsp; + Delete items that are no longer needed. <br> - Learn the differences between Query and Scan. | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn how to connect DynamoDB with AWS Lambda. <br> - Learn about the IAM permissions Lambda needs to access DynamoDB. <br> - **Hands-on:** <br>&emsp; + Grant Lambda access to DynamoDB. <br>&emsp; + Use Python to read data from the table. <br>&emsp; + Check the data returned from Lambda. | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Continue practicing with DynamoDB and Lambda. <br> - **Hands-on:** <br>&emsp; + Write a Lambda function that adds and updates data. <br>&emsp; + Verify the data after the operations. <br>&emsp; + Check for access and permission errors. <br>&emsp; + Delete resources that are no longer in use. <br> - Summarize what was learned during the week. | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 7 Achievements

* Understood that Amazon DynamoDB is a NoSQL database service on AWS that stores and retrieves data without requiring you to manage database servers.

* Understood the differences between SQL and NoSQL:
  * SQL: stores data in tables of rows and columns and usually uses the SQL language to query it.
  * NoSQL: supports several data storage models and suits applications that need flexible scalability.

* Understood the basic components of DynamoDB:
  * Table: where the data is stored.
  * Item: a single data record in a table.
  * Attribute: the pieces of information that make up an item.
  * Partition Key: the key used to identify and partition data.
  * Sort Key: an additional key used to order and distinguish items that share the same partition key.

* Learned how to create and manage tables in DynamoDB:
  * Created a table and named it.
  * Set up the Partition Key and Sort Key.
  * Added data to the table.
  * Checked the table's information and status.

* Learned about the read and write capacity modes:
  * On-demand: adjusts automatically to the number of requests.
  * Provisioned: read and write capacity is configured in advance.
  * Understood how each mode affects resource usage and cost.

* Practiced managing data in DynamoDB:
  * Added new data with PutItem.
  * Read data with GetItem.
  * Updated data with UpdateItem.
  * Deleted data with DeleteItem.
  * Learned the differences between Query and Scan when retrieving data.

* Learned how to connect DynamoDB with AWS Lambda:
  * Configured an IAM role so Lambda can access the table.
  * Used Python to read and write data.
  * Checked the data returned when Lambda ran.
  * Learned how to handle errors caused by insufficient permissions.

* Gained a better understanding of how services work together in a serverless system:
  * API Gateway receives requests from users.
  * Lambda processes the requests.
  * DynamoDB stores and manages the data.
  * The result is returned to the user as JSON.

* Learned how to check for and delete unused resources after finishing a lab to avoid unnecessary costs.