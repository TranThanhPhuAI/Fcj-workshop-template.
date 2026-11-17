---
title: "Blog 1"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---


# AWS DYNAMODB: THE TABLE STILL HAS CAPACITY, SO WHY ARE WRITES BEING THROTTLED?

When operating Amazon DynamoDB, you may run into a situation where your application keeps writing to the Base Table, CloudWatch shows the table still has write capacity, yet the API occasionally returns `ThrottlingException` or `ProvisionedThroughputExceededException`. The first instinct is usually to increase Write Capacity or switch to On-Demand, but that is not necessarily the cause: a Global Secondary Index (GSI) may be what is causing writes to the Base Table to be throttled.

Key takeaways:

* DynamoDB updates a GSI asynchronously (eventual consistency). When the GSI cannot keep up with the updates propagated from the Base Table, DynamoDB throttles writes to the Base Table to maintain consistency → the **GSI back-pressure** phenomenon.
* Each GSI has its own Partition Key, data distribution, and throughput limits. A Base Table that is evenly distributed (for example by `customerId`) does not guarantee that the GSI is evenly distributed too.
* A GSI that uses a low-cardinality attribute (such as `status`: `PENDING`, `PROCESSING`, `COMPLETED`) as its Partition Key can easily create a hot partition under a heavy write workload.
* When the `status` value changes, DynamoDB performs two writes on the GSI: it deletes the index entry for the old status and writes the index entry for the new status → a workload that changes status constantly consumes more GSI write capacity than expected.
* Diagnostic information is in the exception's `ThrottlingReasons`, which contains `reason` (the type of limit) and `resource` (the ARN of the Table or Index causing the throttling). The throttled resource can differ from the resource your application is writing to directly.
* Increasing capacity or switching to On-Demand does not fix a hot partition: partition/key-range limits apply to both provisioned and on-demand tables.
* You can verify this with CloudWatch (`ConsumedWriteCapacityUnits`, `WriteProvisionedThroughputThrottleEvents`, `WriteKeyRangeThroughputThrottleEvents`) and CloudWatch Contributor Insights.

This matters especially when designing a GSI for a write-heavy workload: a single bottleneck in the data model can become the bottleneck of the entire write path, so identify the right resource and the right type of limit before increasing capacity or changing the data model.

## Image

![Diagram of GSI back-pressure throttling writes to the base table](https://github.com/thanhphu12/thanhphu12/blob/main/dynamodb_gsi_throttling.png)

## Links

* [Understanding GSI write throttling and back pressure](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html)
* [Diagnosing throttling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-diagnosing-workflow.html)
* [Key range throughput exceeded](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-key-range-limit-exceeded-mitigation.html)
* [Global Secondary Indexes – Provisioned throughput considerations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
* [Enhanced throttling observability in Amazon DynamoDB](https://aws.amazon.com/blogs/database/enhanced-throttling-observability-in-amazon-dynamodb/)

## Guide

Running example: an order management system with a Base Table `Orders` (Partition Key `customerId`, Sort Key `orderId`) and a GSI `StatusIndex` (Partition Key `status`, Sort Key `createdAt`). The application updates order statuses frequently.

### Step 1: Read ThrottlingReasons in the exception

Instead of only looking at the overall Write Capacity chart, check `ThrottlingReasons`:

```json
{
  "ThrottlingReasons": [
    {
      "reason": "IndexWriteKeyRangeThroughputExceeded",
      "resource": "arn:aws:dynamodb:us-east-1:123456789012:table/Orders/index/StatusIndex"
    }
  ]
}
```

This is an illustrative example, but it shows two things:

* `IndexWriteKeyRangeThroughputExceeded`: write throughput on a key range (partition) of the GSI has exceeded its limit.
* The ARN points to `StatusIndex`, not the Base Table.

At this point, what needs investigating is the write distribution on the GSI, rather than assuming by default that the Base Table lacks capacity.

### Step 2: Check metrics for the correct GSI

Look at the metrics for the exact GSI named in `resource`, not just the Base Table's aggregate metrics:

* `ConsumedWriteCapacityUnits`: write capacity consumed.
* `WriteProvisionedThroughputThrottleEvents`: throttling caused by exceeding provisioned capacity.
* `WriteKeyRangeThroughputThrottleEvents`: throttling caused by exceeding the partition limit.
* CloudWatch Contributor Insights (*Throttled keys* mode): identifies the keys that are throttled most often, at low cost because it only processes data when throttling occurs.

### Step 3: Identify the right case

| Reason | Meaning | How to handle it |
|---|---|---|
| `IndexWriteProvisionedThroughputExceeded` | The GSI lacks Provisioned Write Capacity | Increase the GSI's Provisioned WCU or adjust Auto Scaling |
| `IndexWriteKeyRangeThroughputExceeded` | The GSI has a hot partition (key range exceeds its limit) | Review the data model, see Step 4 |
| `IndexWriteMaxOnDemandThroughputExceeded` | Exceeded the maximum throughput configured for the on-demand table | Check and adjust the maximum |
| `IndexWriteAccountLimitExceeded` | Exceeded the account's per-region throughput limit | Check the account limits |

### Step 4: Handle a hot partition on the GSI

Partition-level limits apply to both provisioned and on-demand tables, so increasing total capacity or switching to On-Demand is not guaranteed to fix the problem if traffic still concentrates on a few partitions. DynamoDB has adaptive mechanisms such as split-for-heat; if the throttling lasts only briefly and then clears on its own, the table may have adjusted itself. If throttling persists, review the data model:

* Redesign the GSI Partition Key to distribute writes more evenly.
* Use a composite key that combines a high-cardinality attribute, for example `ACTIVE#customerId`.
* Apply write sharding where it fits your access patterns, for example `status#shardId`.
* Optimize the GSI projection: updating attributes that are not projected into the GSI does not generate writes to that GSI.

All of these options come with trade-offs: reads must query each shard and aggregate the results in the application, and you may even need to change application logic and the data model. Note that simply adding a Sort Key to the GSI does not mean writes are evenly distributed. So don't change the data model before you have pinpointed the exact cause of the throttling.

### Step 5: System design lessons

* Evaluate the data distribution of each GSI, not just the Base Table.
* Think carefully about low-cardinality attributes such as `status`, `type`, `category`, or booleans before using them as a GSI Partition Key for a high-write-throughput workload.
* When you encounter throttling, find the right resource and the right type of limit before increasing capacity.
