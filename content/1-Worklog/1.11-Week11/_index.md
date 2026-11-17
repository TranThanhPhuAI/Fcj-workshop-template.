---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Learn about CI/CD and how to automate application deployment on AWS.
* Understand how AWS CodePipeline and AWS CodeBuild work.
* Learn how to connect GitHub to the CI/CD services on AWS.
* Practice creating a pipeline that automatically builds and deploys an application to Amazon ECS.
* Learn how to check for and handle errors during deployment.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Learn about CI/CD and how it works. <br> - Distinguish between Continuous Integration and Continuous Delivery. <br> - Learn about the services: <br>&emsp; + AWS CodePipeline. <br>&emsp; + AWS CodeBuild. <br>&emsp; + AWS CodeDeploy. <br> - Learn the process of automatically deploying an application on AWS. | 23/11/2026 | 23/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn how to use GitHub to manage source code. <br> - Learn about the buildspec.yml file in AWS CodeBuild. <br> - **Hands-on:** <br>&emsp; + Create a repository on GitHub. <br>&emsp; + Push the application's source code to GitHub. <br>&emsp; + Write a buildspec.yml file to configure the build process. | 24/11/2026 | 24/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn how to create a build project in AWS CodeBuild. <br> - **Hands-on:** <br>&emsp; + Create a CodeBuild project. <br>&emsp; + Connect it to the GitHub repository. <br>&emsp; + Configure it to build a Docker image and push it to ECR. <br>&emsp; + Run a test build and check the build logs. | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn how to create a pipeline in AWS CodePipeline. <br> - **Hands-on:** <br>&emsp; + Create a pipeline connected to GitHub. <br>&emsp; + Add a build stage that uses CodeBuild. <br>&emsp; + Configure a deploy stage to Amazon ECS. <br>&emsp; + Check the status of each stage when the pipeline runs. | 26/11/2026 | 26/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Continue practicing with and checking the pipeline that was created. <br> - **Hands-on:** <br>&emsp; + Change the source code and push it to GitHub. <br>&emsp; + Check whether the pipeline runs automatically. <br>&emsp; + Check the application on ECS after the update. <br>&emsp; + View the logs and investigate the cause if the pipeline fails. <br> - Summarize what was learned and clean up unused resources. | 27/11/2026 | 27/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 11 Achievements

* Understood that CI/CD is a method that automates building, testing, and deploying applications, reducing manual work.

* Grasped the basic concepts of CI/CD:
  * Continuous Integration (CI): automatically integrates and tests code whenever there is a change.
  * Continuous Delivery (CD): prepares the application so it can be deployed once the testing steps are complete.
  * Continuous Deployment: automatically pushes changes to the deployment environment when the configured conditions are met.

* Understood the roles of the CI/CD services on AWS:
  * AWS CodePipeline: manages and automates the steps in the deployment process.
  * AWS CodeBuild: automatically builds and tests source code.
  * AWS CodeDeploy: helps automatically deploy applications to supported environments.

* Learned how to use GitHub to manage source code:
  * Created a repository and pushed code to GitHub.
  * Used Git to update the source code.
  * Learned how to connect GitHub to AWS.
  * Understood how a pipeline detects changes in a repository.

* Learned and practiced using AWS CodeBuild:
  * Created a build project in the AWS Console.
  * Configured the code source from GitHub.
  * Used a buildspec.yml file to define the build steps.
  * Built a Docker image and pushed it to Amazon ECR.
  * Checked the build logs and build status.

* Learned how to create and configure AWS CodePipeline:
  * Source stage: gets the source code from GitHub.
  * Build stage: uses CodeBuild to build the application.
  * Deploy stage: deploys the new version of the application to Amazon ECS.
  * Checked the status of each stage as the pipeline ran.

* Practiced checking the automated deployment process:
  * Changed the source code on the local machine.
  * Pushed the new code to GitHub.
  * Watched the pipeline automatically carry out the build and deploy steps.
  * Checked the application on ECS after the update.

* Learned about some common errors when using CI/CD:
  * CodeBuild cannot get the source code.
  * A misconfigured buildspec.yml file.
  * Insufficient permissions to access Amazon ECR or ECS.
  * The pipeline failing at the build stage or the deploy stage.
  * Learned how to read logs to find the cause and fix the error.

* Gained a better understanding of how AWS services work together in a CI/CD process:
  * GitHub stores the source code.
  * CodePipeline manages the automated deployment process.
  * CodeBuild builds the Docker image.
  * Amazon ECR stores the image.
  * Amazon ECS runs the new version of the application.

* Learned how to check for and clean up unused resources after practicing to avoid unnecessary AWS costs.