---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Learn about Amazon S3 and how to store data on AWS.
* Learn how to create, manage, and control access to S3 buckets.
* Learn how to use S3 to host a static website.
* Practice uploading data and configuring Static Website Hosting.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| Mon | - Learn about Amazon S3 and how it works. <br> - Learn the basic components: <br>&emsp; + Buckets and Objects. <br>&emsp; + S3 Storage Classes. <br>&emsp; + S3 Versioning. <br> - **Hands-on:** Create an S3 bucket and upload files to AWS. | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | - Learn how to manage files on Amazon S3. <br> - Learn how to control access to a bucket. <br> - **Hands-on:** <br>&emsp; + Upload and download files. <br>&emsp; + Create folders in S3. <br>&emsp; + Enable Versioning and check the versions of a file. | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Learn how to host a website with Amazon S3. <br> - Learn about Static Website Hosting and Bucket Policies. <br> - **Hands-on:** <br>&emsp; + Create a simple HTML website. <br>&emsp; + Upload the website files to S3. <br>&emsp; + Configure Static Website Hosting. | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Continue practicing website deployment on S3. <br> - Learn about Block Public Access and website access permissions. <br> - **Hands-on:** <br>&emsp; + Configure a Bucket Policy for the website. <br>&emsp; + Access the website through the S3 website endpoint. <br>&emsp; + Edit and update the website content. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | - Learn more about data security on Amazon S3. <br> - **Hands-on:** <br>&emsp; + Review the website that was created. <br>&emsp; + Check access permissions and the files in the bucket. <br>&emsp; + Learn how to troubleshoot Access Denied errors. <br> - Summarize what was learned and clean up unused resources. | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 4 Achievements

* Understood that Amazon S3 is a data storage service on AWS that can be used to store files, images, and other data.

* Grasped the basic components of Amazon S3:
  * Bucket: the container that holds objects in S3.
  * Object: the files and data stored in a bucket.
  * Storage Classes: storage tiers suited to different usage needs.
  * Versioning: keeps multiple versions of an object when it changes.

* Learned how to create and manage S3 buckets:
  * Created a bucket and chose a Region.
  * Uploaded and downloaded files.
  * Created folders to organize data.
  * Enabled Versioning and checked the versions of a file.

* Learned about access control and data security on S3:
  * S3 Bucket Policy: sets access permissions for a bucket.
  * Block Public Access: restricts public access.
  * Distinguished between data that can be accessed publicly and data that stays private.

* Practiced deploying a static website on Amazon S3:
  * Built a simple website with HTML and CSS.
  * Uploaded the website files to an S3 bucket.
  * Configured Static Website Hosting.
  * Set public read permissions for the files the website needs.
  * Accessed the website through the S3 website endpoint.

* Learned how to edit and update website content:
  * Changed the content of the HTML file.
  * Re-uploaded the file to S3.
  * Verified the website content after the update.

* Learned about some common errors when using S3:
  * Access Denied because the right access permissions were not configured.
  * The website not displaying because the index.html file is missing.
  * Unable to access files when the Bucket Policy is incorrect.

* Gained a better understanding of how to use Amazon S3 to store data and deploy a static website without managing servers.

* Learned how to check for and delete unused resources after finishing a lab to avoid unnecessary costs.