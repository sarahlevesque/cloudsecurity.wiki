## Authentication Services and Access Control
(Pricing gathered online through search and from [AWS](https://aws.amazon.com/pricing/?aws-products-pricing.sort-by=item.additionalFields.productNameLowercase&aws-products-pricing.sort-order=asc&awsf.Free%20Tier%20Type=*all&awsf.tech-category=*all)

AWS S3 Storage
- Storage Costs can be approximately $0.023 per GB per month for storage 
- considering the keys are only 750 bytes per key, the pricing for storage is incredibly low

AWS Lambda
- The first 1 million requests are free, and after it is $0.20 for every million requests. Even with widespread company use of lambda services, we don't expect that this service will end up costly, as it is only used by the company and its clients

AWS Key Management Service
- Each key costs $1 to maintain per month, and we expect to have at least 7 active keys, with additional keys for every admin/staff/client. This could be a bit pricier than other services, but not overly expensive.

AWS CloudWatch and CloudTrail:
- Monitoring is free for up to 10 metrics and 5 alarms, and every additional one is 30 cents. We do not exceed this basic monitoring by much, therefore the cost is low.
- CloudTrail logging are $2 per 100,000 events. With the security of our system, we don't expect these logs to be filled often, and thus the cost is incredibly low.

AWS API Gateway
- Costs $3.50 per million calls, again a low cost for our use purposes

EC2 Instances
- We use a _t2.small_ instance, which costs $0.023 per hour for on-demand pricing. Thus, if we have it active all day every day, it would cost roughly $17 a month.

## Overall, we estimate our monthly costs, depending on the number of staff, would be around $100 dollars and likely less (not including AWS account payment)





