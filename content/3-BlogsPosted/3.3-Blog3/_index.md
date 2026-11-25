---
title: "Blog 3"
date: 2026-11-23
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AUTOMATING ETL PIPELINES FROM POSTGRESQL TO AMAZON REDSHIFT WITH AWS GLUE

Moving data from a transactional database into a data warehouse often turns into a pile of hand-written scripts that break whenever the source schema changes. AWS Glue simplifies data preparation, integration and transformation for analytics without requiring you to manage infrastructure. By combining Crawlers, the Data Catalog and ETL Jobs, you can build a pipeline from RDS PostgreSQL to Amazon Redshift that adapts to schema changes with almost no code edits.

Key points to know:

* AWS Glue Crawler automatically scans data sources (Amazon S3, RDS PostgreSQL, Amazon Redshift) to extract their schemas.
* AWS Glue Data Catalog is a centralized metadata repository that manages schema information and keeps versions of your tables.
* AWS Glue ETL Job extracts, transforms and writes data from source to target based on the metadata stored in the Data Catalog.
* Crawler behavior is customizable: incremental crawls, schema change handling, partition indexes, and faster crawling with S3 event notifications.
* When the source table gains new columns, re-running the Crawler creates a new schema version in the Data Catalog and keeps the old one, so the ETL code does not need manual edits.
* Use Exclude Patterns to skip tables that are too large or irrelevant to the analytics use case.
* Networking is a common failure point: Glue needs JDBC connections, an IAM Role, open Security Group ports (5432 for PostgreSQL, 5439 for Redshift) and an S3 VPC Endpoint.

Practical rule: let the Crawler own the schema and let the ETL Job read it from the Data Catalog. When the source changes, you re-crawl instead of rewriting code.

## Image

![AWS Glue architecture diagram](</images/3-Blog/Tự động hóa Pipeline ETL từ PostgreSQL sang Amazon Redshift với AWS Glue.png>)

## Post link

[Facebook](https://www.facebook.com/share/p/xxxxxxxxxx/)

## Reference links

* [AWS Glue](</images/3-Blog/Tự động hóa Pipeline ETL từ PostgreSQL sang Amazon Redshift với AWS Glue.png>)
* [Customizing crawler behavior](https://docs.aws.amazon.com/glue/latest/dg/crawler-configuration.html)
* [Video walkthrough](https://www.youtube.com/watch?v=obUopB5sJ8A)

## Guide

Example used throughout: migrate business tables (`stores`, `staffs`, `categories`, ...) from RDS PostgreSQL to Amazon Redshift for analytics, skipping `orders` and `order_items`.

### Step 1: Set up networking and security

* In AWS Glue, create two JDBC Connections: one for RDS PostgreSQL and one for Amazon Redshift. The PostgreSQL connection string looks like this:

```text
jdbc:postgresql://<endpoint>:<port>/<database>
```

* Attach an IAM Role to Glue with `AWSGlueServiceRole` plus access to RDS and S3.
* Open the Security Group ports: `5432` for PostgreSQL and `5439` for Redshift.
* Create an S3 VPC Endpoint so Glue can reach S3 privately.

### Step 2: Configure the Glue Crawler

* Point the Crawler at RDS PostgreSQL through the JDBC connection.
* Specify the data path as `databasename/schemaname/tablename`, for example `postgres/bike_store/stores`.
* Add Exclude Patterns for tables you do not want to migrate, such as `orders` and `order_items`.
* Run the Crawler. The table schemas are written to the Glue Data Catalog.

### Step 3: Handle schema changes automatically

* Suppose the source table `staffs` gets two new columns, `new_column` and `new_column_1`.
* Re-run the Crawler instead of editing the ETL code.
* Open the table in the Data Catalog and check its versions: Version 1 holds the new schema and Version 0 is preserved.

### Step 4: Run the Glue ETL Job

* Create an ETL Job that references the tables in the Data Catalog rather than a hard-coded schema.
* The Job extracts data from RDS PostgreSQL and loads it directly into Amazon Redshift.
* Run the Job, then query Redshift to verify the rows and columns arrived.

### Step 5: Other notes

* **Cost and scope:** crawl only what you need. Exclude Patterns and incremental crawls keep run time and cost down.
* **Connectivity issues:** if the Crawler or Job cannot connect, check the Security Group ports, the IAM Role and the S3 VPC Endpoint first.
* **Design lesson:** treat the Data Catalog as the single source of truth for schema, so schema changes become a re-crawl rather than a code change.