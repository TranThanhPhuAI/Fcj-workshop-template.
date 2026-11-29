---
title: "Blogs Posted"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---


This section lists the blogs I've posted to [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - AWS DYNAMODB: THE TABLE STILL HAS CAPACITY, SO WHY ARE WRITES BEING THROTTLED?](3.1-blog1/)
Ever seen DynamoDB throttle your writes while the table clearly has capacity left? In this post I look at how a struggling Global Secondary Index can push back on the Base Table, how to find the real culprit in `ThrottlingReasons` and CloudWatch, and why fixing a hot partition usually means redesigning the key rather than just adding capacity.

### [Blog 2 - AWS NAT GATEWAY: TRAFFIC TO S3/DYNAMODB IS BURNING MONEY AND NO ONE NOTICES](3.2-blog2/)
A surprisingly high NAT Gateway bill often comes from S3 and DynamoDB traffic that never needed to go through it. This post shows how a free Gateway VPC Endpoint fixes that with no code changes, why traffic sometimes still goes through the NAT afterward, and when an Interface Endpoint is the better choice.

### [Blog 3 - AUTOMATING ETL PIPELINES FROM POSTGRESQL TO AMAZON REDSHIFT WITH AWS GLUE](3.3-blog3/)
Hand-written ETL scripts tend to break every time the source schema changes. Here I build a PostgreSQL to Redshift pipeline with AWS Glue, where the Crawler and Data Catalog own the schema, so a change just means re-running the Crawler. I also cover the networking and IAM setup that usually trips people up.