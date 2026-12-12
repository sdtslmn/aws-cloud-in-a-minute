# A web app that survives a zone failure on AWS, and what it costs

From the How to Design series. The goal: one Availability Zone goes down and the app keeps serving users.

## The design

- Three Availability Zones, with 50% spare capacity.
- **Route 53 → Application Load Balancer** in three zones, with **AWS WAF**.
- One **Auto Scaling group** across three zones, with ELB health checks turned on.
- **RDS Multi-AZ**.
- A **NAT gateway per zone**, and interface endpoints in two or more zones.
- No state on EBS volumes.

## The hidden single points

- One NAT gateway for all zones: if its zone fails, private subnets everywhere lose outbound access.
- An interface endpoint in one zone only.
- Anything that keeps state on a single instance's disk.

## The monthly bill

us-east-1, on-demand list prices checked in November 2026, 730 hours:

- **About $1,014 a month** for the Multi-AZ design: 9 × m7g.large, RDS db.m7g.large Multi-AZ with 100 GB, 3 NAT gateways, ALB, WAF, one interface endpoint in 3 zones, 6 public IPv4 addresses, Route 53.
- **About $609 a month** for the same app in one zone.
- **The zones add about $405 a month.**

Prices change. Check them in the AWS Pricing Calculator before you rely on these numbers.

Full write-up: https://awscloudinaminute.substack.com/p/survive-zone-failure-aws-whole-design
