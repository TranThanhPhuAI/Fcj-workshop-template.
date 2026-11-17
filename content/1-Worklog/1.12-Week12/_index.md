---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

* Build a simple task management application on AWS.
* Apply the knowledge learned to deploy a real application.
* Learn how to combine AWS services in a single system.
* Test and finalize the application, and wrap up the learning process.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Come up with an idea for a task management mini project. <br> - Define the main features: <br>&emsp; + Add and view tasks. <br>&emsp; + Update task status. <br>&emsp; + Delete tasks. <br> - Draw the architecture diagram and choose suitable AWS services. | 30/11/2026 | 30/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Start building the application in Python. <br> - Learn how to connect the application to DynamoDB. <br> - **Hands-on:** <br>&emsp; + Create a task management API. <br>&emsp; + Create a table to store task information. <br>&emsp; + Test the add, update, and delete functions. | 01/12/2026 | 01/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn how to package the application for deployment on AWS. <br> - **Hands-on:** <br>&emsp; + Write a Dockerfile for the application. <br>&emsp; + Build the Docker image. <br>&emsp; + Run the container locally. <br>&emsp; + Push the image to Amazon ECR. | 02/12/2026 | 02/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Continue deploying the application to AWS. <br> - **Hands-on:** <br>&emsp; + Create an ECS service that uses Fargate. <br>&emsp; + Configure the connection to DynamoDB. <br>&emsp; + Check the application after deployment. <br> - Investigate and fix some errors encountered while running the application. | 03/12/2026 | 03/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Re-test the application's features. <br> - **Hands-on:** <br>&emsp; + Check the application update process through CI/CD. <br>&emsp; + View the logs in CloudWatch. <br>&emsp; + Check the data in DynamoDB. <br> - Summarize the hands-on results and finalize the report. <br> - Clean up AWS resources that are no longer in use. | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 12 Achievements

* Understood the process of building and deploying a simple application on AWS, from coming up with the idea to putting the application into operation.

* Learned how to plan and design a mini project:
  * Defined the features the application needs.
  * Chose suitable technologies and AWS services.
  * Drew an architecture diagram to describe the components of the system.
  * Broke the work into steps to make it easier to carry out.

* Practiced building a task management application in Python:
  * Created an API to add tasks and view the task list.
  * Built the functions to update and delete tasks.
  * Checked the input data and the results returned.
  * Learned how to handle some errors when calling the API.

* Learned how to use Amazon DynamoDB to store data for the application:
  * Created a table to store task information.
  * Set the primary key for the data.
  * Connected the Python application to DynamoDB.
  * Added, updated, and queried data.
  * Checked the data after running the functions.

* Applied Docker to package the application:
  * Wrote a Dockerfile for the Python application.
  * Built a Docker image from the source code.
  * Ran the container locally.
  * Tested the application before deploying it to AWS.

* Practiced deploying the application on AWS:
  * Used Amazon ECR to store the Docker image.
  * Used Amazon ECS and AWS Fargate to run the application.
  * Configured DynamoDB access permissions for the application.
  * Checked the container status after deployment.
  * Checked that the application could be accessed and used.

* Learned how to check and update the application through CI/CD:
  * Updated the source code on GitHub.
  * Tracked the build and deploy process.
  * Checked the application version after the update.
  * Viewed logs to find the cause when a deployment ran into errors.

* Gained a better understanding of how AWS services work together in a single system:
  * Amazon ECR: stores Docker images.
  * Amazon ECS and Fargate: deploy and run the application.
  * Amazon DynamoDB: stores the data.
  * AWS CodePipeline: automates the deployment process.
  * Amazon CloudWatch: tracks logs and system activity.

* Summarized the knowledge and skills learned over the 12 weeks:
  * Understood how to use and manage AWS services.
  * Learned how to deploy applications in the cloud.
  * Gained more experience working with Docker and CI/CD.
  * Learned how to find documentation and handle errors during practice.
  * Understood the importance of security, monitoring, and cost management on AWS.

* Learned how to check for and clean up unused resources after finishing the practice to avoid unnecessary costs.