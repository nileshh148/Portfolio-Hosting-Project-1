# Cost management

This project uses managed AWS services that may incur charges. Actual cost depends on region, traffic, storage, requests, data transfer and current AWS pricing. Check the AWS Billing console for the account's real usage.

## Monitor usage

1. Review AWS Billing and Cost Explorer regularly.
2. Review service-level costs for Amazon S3 and Amazon CloudFront.
3. Create an AWS Budget with email notifications appropriate to your expected spend.
4. Check unexpected line items and investigate the linked service and resource.

**Important:** an AWS Budget alert is a notification mechanism, not a hard spending cap. It does not guarantee that usage stops when a threshold is reached.

## Cost-control checklist

- [ ] Keep only the website objects and versions you need.
- [ ] Review S3 storage and request usage.
- [ ] Review CloudFront data transfer and request usage.
- [ ] Remove unused test resources only after confirming they are not used by another project.
- [ ] Review optional services and protections separately for their charges.
- [ ] Check the current AWS pricing pages before making cost estimates.

## Safe cleanup

Before deleting anything, identify the exact bucket, distribution and related resources. Confirm that the resource belongs only to this project and that you have a backup of required website files. Disabling or deleting a distribution can take time and may affect the live portfolio.

Do not delete shared IAM roles, policies, buckets or networking resources simply because they appear in a project cost report.
