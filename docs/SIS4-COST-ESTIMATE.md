# SIS 4 — AWS Cost Estimate

## Workload

Project: SIS3 Orders Application
Region: eu-central-1 (Frankfurt)
Pricing model: Before discounts and Free Tier
Scenario: 10,000 orders per month
Infrastructure runtime: 730 hours per month

## Architecture

Client -> ALB -> ECS Fargate API -> SNS -> SQS
-> Lambda -> DynamoDB

## AWS Pricing Calculator Results

| Service | Monthly cost (USD) |
|---|---:|
| ECS Fargate | 10.36 |
| Application Load Balancer | 19.72 |
| Public IPv4 addresses | 10.95 |
| AWS Lambda | 0.01 |
| Amazon SNS | <0.01 |
| Amazon SQS | 0.01 |
| Amazon DynamoDB | 0.01 |
| Amazon CloudWatch | 3.46 |
| **Total (Calculator)** | **44.52** |

Values are rounded for display. The total is taken
directly from the AWS Pricing Calculator.

## Calculation Assumptions

- ECS: 1 Linux/x86 task, 0.25 vCPU, 0.5 GB RAM.
- ALB: 1 load balancer operating for 730 hours/month.
- Public IPv4: 3 addresses (scenario assumption).
- Lambda: 10,000 invocations, 128 MB, 200 ms each.
- SNS: 10,000 publish requests and 10,000 SQS deliveries.
- SQS: 30,000 standard queue requests.
- DynamoDB: 10,000 writes, approximately 0.01 GB stored.
- CloudWatch: 1 custom metric, 1 standard alarm,
  1 dashboard, 0.1 GB logs ingested,
  0.1 GB Logs Insights data scanned.

All request volumes, duration, traffic, and data sizes
are documented assumptions, not measured production usage.

## Cost Per Order

Average allocated monthly cost per order:

44.52 USD / 10,000 orders = 0.004452 USD/order

This includes fixed infrastructure costs. It is not
the marginal cost of processing one additional order.

## Additional Considerations

- No NAT Gateway is deployed.
- CloudWatch log retention is 7 days.
- AWS X-Ray tracing is enabled. Its separate cost is not
  included in the Calculator total.
- Additional data transfer, ECR storage, and potential
  monitoring costs are not fully modeled.
- Actual bills depend on resource uptime, usage,
  regional pricing, free allowances, and credits.

## Cost Optimization

The main expenses are ECS Fargate, the ALB, and public
IPv4 addresses. Removing the development stack when
not needed reduces these ongoing charges.

Source: AWS Pricing Calculator, SIS4-Cost-Estimate.
