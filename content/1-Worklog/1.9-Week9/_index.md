---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Learn about AWS CloudFormation and how to automate resource deployment on AWS.
* Understand how to use CloudFormation templates and stacks.
* Get familiar with writing YAML files to configure AWS resources.
* Practice creating, updating, and managing resources with CloudFormation.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Learn about AWS CloudFormation and how it works. <br> - Learn about the Infrastructure as Code (IaC) model. <br> - Learn the basic components: <br>&emsp; + Template. <br>&emsp; + Stack. <br>&emsp; + Stack Events. <br> - Learn how CloudFormation automatically creates resources on AWS. | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn how to write a CloudFormation template in YAML. <br> - Learn the sections of a template: <br>&emsp; + Parameters. <br>&emsp; + Resources. <br>&emsp; + Outputs. <br> - **Hands-on:** <br>&emsp; + Create a simple YAML file. <br>&emsp; + Write a configuration that creates an S3 bucket with CloudFormation. | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn how to create a CloudFormation stack. <br> - **Hands-on:** <br>&emsp; + Upload the YAML file to CloudFormation. <br>&emsp; + Create a stack from the template. <br>&emsp; + Check for the CREATE_COMPLETE status. <br>&emsp; + Check the resources created by the stack. | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn how to update a CloudFormation stack. <br> - Learn about change sets and stack events. <br> - **Hands-on:** <br>&emsp; + Edit the content of the YAML file. <br>&emsp; + Update the stack that was created. <br>&emsp; + Check the changes and the stack status. <br> - Learn about some errors that occur when deploying a template. | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn how to manage and delete a CloudFormation stack. <br> - **Hands-on:** <br>&emsp; + Review the resources in the stack. <br>&emsp; + View the stack events and outputs. <br>&emsp; + Delete the stack after the practice. <br>&emsp; + Check that the resources were deleted. <br> - Summarize what was learned during the week. | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 9 Achievements

* Understood that AWS CloudFormation is a service that automatically creates and manages AWS resources through configuration files.

* Grasped the concept of Infrastructure as Code (IaC):
  * Uses code to describe and deploy infrastructure.
  * Reduces manual configuration steps.
  * Allows a template to be reused to deploy resources many times.

* Understood the basic components of CloudFormation:
  * Template: the file that holds the configuration of AWS resources.
  * Stack: the group of resources managed by CloudFormation.
  * Stack Events: show the process of creating, updating, and deleting resources.
  * Change Sets: let you preview changes before updating a stack.

* Learned how to write a CloudFormation template in YAML:
  * Parameters: declare the input values for the template.
  * Resources: define the resources to create on AWS.
  * Outputs: display output information after deployment.
  * Understood how the sections of a template relate to each other.

* Practiced creating and deploying a CloudFormation stack:
  * Created a YAML file to configure an S3 bucket.
  * Uploaded the template to CloudFormation.
  * Created a stack from the prepared template.
  * Checked for the CREATE_COMPLETE status.
  * Checked the resources created in the AWS Console.

* Learned how to update resources with CloudFormation:
  * Edited the configuration in the YAML file.
  * Updated the stack with the new template.
  * Viewed the changes through change sets.
  * Tracked the update status in the stack events.

* Learned how to check for some common errors when using CloudFormation:
  * A YAML file with syntax errors.
  * Configuration information missing from the template.
  * An account without enough permissions to create resources.
  * A stack that cannot be deployed and moves to a failed state.

* Learned how to manage and delete resources with CloudFormation:
  * Checked the list of resources in the stack.
  * Viewed the outputs and events.
  * Deleted the stack when it was no longer needed.
  * Checked for and cleaned up any remaining resources after deleting the stack.

* Gained a better understanding of the benefits of CloudFormation in automating the deployment and management of AWS infrastructure.