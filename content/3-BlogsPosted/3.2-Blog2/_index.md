---
title: "Blog 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---


# AWS NAT GATEWAY: TRAFFIC TO S3/DYNAMODB IS BURNING MONEY AND NO ONE NOTICES

When workloads in a private subnet (Lambda in a VPC, ECS, EC2) constantly read from and write to Amazon S3 and Amazon DynamoDB, your end-of-month bill may show an unusually high NAT Gateway line item even though you never deliberately "call out to the internet". The cause may be that the traffic to S3 and DynamoDB is flowing through the NAT Gateway and being charged per GB, while a Gateway VPC Endpoint could carry the same traffic at no additional cost.

Key points to remember:

* NAT Gateway charges at two layers: an hourly charge (even when there is almost no traffic) and a data processing charge per GB. In the example on the AWS VPC pricing page, the rate is $0.045 per hour and $0.045 per GB; prices vary by Region.
* The data processing charge applies to traffic passing through in both directions, and it is separate from data transfer charges to the internet.
* A Gateway VPC Endpoint lets you reach S3 and DynamoDB without an internet gateway or NAT device, at no additional charge (no hourly charge, no data processing charge). Only S3 and DynamoDB support this endpoint type.
* A Gateway Endpoint works through the route table: a route whose destination is an AWS-managed prefix list and whose target is the endpoint. The more specific route wins over the default route `0.0.0.0/0 → NAT`, so no application code changes are needed.
* Traffic still goes through the NAT after you create the endpoint if the endpoint is not associated with the right route table, if the S3 bucket is in another Region (prefix lists are per Region), or if the traffic comes from on-premises or another VPC (a gateway endpoint stops at the VPC boundary).
* If the NAT Gateway and the resources are in different Availability Zones, additional data transfer charges apply between them.
* For services other than S3 and DynamoDB (for example ECR, CloudWatch Logs, Secrets Manager), use an Interface Endpoint: it has an hourly charge per AZ and a per-GB charge, but at sufficient traffic volumes it is usually cheaper than going through the NAT.

Practical rule: create Gateway Endpoints for S3 and DynamoDB from the start in every VPC that has private subnets. Sometimes a high bill is not because the system uses a lot, but because the traffic is taking the wrong path.

## Images

![Diagram comparing NAT Gateway and Gateway Endpoint](https://github.com/thanhphu12/thanhphu12/blob/main/nat_gateway_vs_gateway_endpoint.png)

## Link to original article

[Facebook] (https://www.facebook.com/share/p/1F1iUiWYay/)

## Document links 

* [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
* [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
* [Gateway endpoints for Amazon DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)
* [NAT gateway pricing](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)

## Guide

Running example: an application runs in a private subnet, the route table has a default route `0.0.0.0/0` pointing to a NAT Gateway, and the application frequently reads from and writes to S3 and DynamoDB.

### Step 1: Confirm the cost comes from the NAT Gateway

* In Cost Explorer, NAT Gateway produces its own usage types: `NatGateway-Hours` (hourly charge) and `NatGateway-Bytes` (data processing charge). If `NatGateway-Bytes` is large, suspect that traffic is flowing through the NAT.
* NAT Gateway, ENI, and cross-AZ charges often sit together under the "EC2-Other" line, so they are easy to overlook because they seem small.
* In CloudWatch, look at the metrics in the `AWS/NATGateway` namespace to see how much data passes through each NAT Gateway.

### Step 2: Create Gateway Endpoints for S3 and DynamoDB

You can create them through the AWS Management Console (VPC → Endpoints → Create endpoint, choose the **Gateway** type) or the AWS CLI:

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxxxxx \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.<region>.s3 \
  --route-table-ids rtb-xxxxxxxx rtb-yyyyyyyy

aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxxxxx \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.<region>.dynamodb \
  --route-table-ids rtb-xxxxxxxx rtb-yyyyyyyy
```

Replace `<region>` and the IDs with your own values. The important part is to list **all route tables of the private subnets** that run your workloads.

### Step 3: Check the route table

Open the private subnet's route table and confirm there is a new route whose destination is a prefix list (in the form `pl-xxxxxxxx`) and whose target is `vpce-xxxxxxxx`. This route is more specific than `0.0.0.0/0 → NAT`, so traffic to S3/DynamoDB will go through the endpoint. Subnets that are not associated with a route table that has the endpoint still use the public service endpoint, meaning they still go through the NAT.

### Step 4: Check security groups and NACLs

You can reference the prefix list in a security group's outbound rules. Network ACLs cannot reference prefix lists, so if a NACL restricts outbound traffic, you need to allow the IP ranges of the corresponding service.

### Step 5: Measure again after the change

Monitor the `AWS/NATGateway` metrics after creating the endpoint: traffic to S3/DynamoDB through the NAT should drop. If it does not, recheck the usual causes: the endpoint is not associated with the right route table, the bucket is in another Region, or the traffic comes from on-premises or another VPC.

### Step 6: Other considerations

* **Cross-AZ:** if resources send or receive a lot of traffic across AZs, place them in the same AZ as the NAT Gateway. This is a trade-off between cost and availability: one NAT for several AZs is cheaper in hourly charges but incurs cross-AZ charges.
* **Other services:** for ECR, CloudWatch Logs, Secrets Manager, and similar services, consider an Interface Endpoint ($0.01 per endpoint per AZ per hour plus $0.01 per GB processed in the example on the pricing page), and work out the break-even point against NAT instead of creating them blindly.
* **Design lesson:** don't treat NAT Gateway as a "free pipe". Every GB that passes through has a price, even when the destination is a service sitting right inside AWS.
