# S3 Access Denied: checklist

Go down the list in order. If the error message names a policy ARN, jump straight to that group.

Full guide with every command: https://awscloudinaminute.substack.com/p/s3-access-denied-every-cause-and

## Something says Deny

- [ ] **A Deny in the bucket policy.** Find the Deny statement and the condition your request fails, such as `aws:SourceVpce`.
- [ ] **An SCP or RCP in AWS Organizations.** The error message names the policy ARN. Send it to whoever runs the organization.
- [ ] **A permissions boundary or session policy.** The S3 action has to be allowed there too, not only on the role.

## Your Allow doesn't match the request

- [ ] **Wrong ARN.** Bucket actions like `s3:ListBucket` go on `arn:aws:s3:::my-bucket`. Object actions go on `arn:aws:s3:::my-bucket/*`.
- [ ] **The object doesn't exist.** Check the key, prefix and case. Without `s3:ListBucket`, a missing object returns 403 instead of 404.

## Encryption

- [ ] **KMS key you can't use.** `aws s3api head-object --bucket my-bucket --key report.csv` shows `SSEKMSKeyId`. Add the KMS permission and check the key policy. Across accounts, use a customer managed key.

## Another account is involved

- [ ] **Only one side allows it.** Your IAM policy and their bucket policy both have to allow it, plus the key policy for a customer managed KMS key.
- [ ] **The object belongs to another account.** Run `aws s3api get-bucket-ownership-controls --bucket my-bucket`. Move ACL permissions into the bucket policy, then set Object Ownership to "Bucket owner enforced".

## Network and public access

- [ ] **Block Public Access.** Run `aws s3api get-public-access-block --bucket my-bucket`. If you're serving files to the public, put CloudFront with origin access control in front instead of opening the bucket.
- [ ] **VPC endpoint policy.** Test from outside the VPC. If that works, add the bucket to the endpoint policy.

## Billing

- [ ] **Requester Pays.** Run `aws s3api get-bucket-request-payment --bucket my-bucket`. If it says Requester, add `--request-payer requester` to the CLI call, or the `x-amz-request-payer: requester` header in an SDK.
