---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Learn about AWS Lambda and the serverless model on AWS.
* Learn how to create and run a Lambda function in Python.
* Learn about Amazon API Gateway and how to connect it to Lambda.
* Practice building a simple API and checking the responses it returns.
* Learn how to monitor Lambda and handle errors when it runs.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Learn about AWS Lambda and how serverless works. <br> - Learn the basic components: <br>&emsp; + Lambda Function. <br>&emsp; + Runtime and Handler. <br>&emsp; + Execution Role. <br> - Learn the differences between Lambda and EC2. | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn how to create a Lambda function on AWS. <br> - **Hands-on:** <br>&emsp; + Create a Lambda function in Python. <br>&emsp; + Write code that returns JSON data. <br>&emsp; + Create a test event and run the function. <br>&emsp; + Check the results after the run. | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn about Amazon API Gateway and how it works. <br> - Learn about REST APIs, HTTP APIs, and the GET and POST methods. <br> - **Hands-on:** <br>&emsp; + Create an HTTP API in API Gateway. <br>&emsp; + Connect API Gateway to Lambda. <br>&emsp; + Create a route and test the API endpoint. | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Continue learning how to handle requests with Lambda. <br> - **Hands-on:** <br>&emsp; + Write a Lambda function that receives data from the API. <br>&emsp; + Send GET and POST requests with Postman. <br>&emsp; + Check the JSON data returned. <br> - Learn how to handle errors when calling the API. | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn how to monitor Lambda activity. <br> - **Hands-on:** <br>&emsp; + View logs in Amazon CloudWatch. <br>&emsp; + Review and edit the Lambda function. <br>&emsp; + Re-test the API that was created. <br>&emsp; + Delete resources that are no longer in use. <br> - Summarize what was learned during the week. | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 6 Achievements

* Understood that AWS Lambda is a service that runs code without requiring you to manage servers directly, making it well suited to building serverless applications.

* Grasped the basic components of AWS Lambda:
  * Lambda Function: holds the code that gets executed.
  * Runtime: the environment the code runs in, such as Python or Node.js.
  * Handler: the function that processes an invocation of Lambda.
  * Execution Role: grants Lambda permission to use AWS services.

* Learned how to create and configure a Lambda function:
  * Created a function using Python.
  * Wrote code that processes input and returns JSON data.
  * Created a test event to test the function.
  * Checked the results and the execution status.

* Understood Amazon API Gateway and how to use it to build APIs:
  * Distinguished between REST APIs and HTTP APIs.
  * Understood how the GET and POST methods work.
  * Learned how to create an API and configure routes.
  * Learned how API Gateway forwards requests to Lambda.

* Practiced connecting API Gateway to Lambda:
  * Created an HTTP API.
  * Connected API Gateway to a Lambda function.
  * Used the API endpoint to send requests.
  * Received and checked the JSON data returned.

* Learned how to use Postman to test APIs:
  * Sent GET and POST requests.
  * Checked the status code and response body.
  * Tried passing data into the API.
  * Investigated the causes of some errors when the API did not return the right result.

* Learned how to monitor and check Lambda with Amazon CloudWatch:
  * Viewed logs when the function was executed.
  * Checked the execution time of Lambda.
  * Read error messages to fix the code.
  * Re-ran the function after fixing errors.

* Gained a better understanding of how AWS services work together to build an application:
  * API Gateway receives requests from users.
  * AWS Lambda processes the data.
  * The result is returned through the API as JSON.

* Learned how to check for and delete unused resources after finishing a lab to avoid unnecessary AWS costs.