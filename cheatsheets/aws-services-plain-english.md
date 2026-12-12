# Every AWS service you need, in plain English

AWS has more than two hundred services. Most projects use these twenty.

![Twenty AWS services in plain English](../images/aws-services-plain-english.jpg)

| Service | In plain English | Reach for it when |
|---|---|---|
| EC2 | A computer you rent | You need full control of the OS (and you'll patch it) |
| Lambda | Runs code when something happens | An API call, S3 upload or queue message should trigger a job of up to 15 minutes |
| ECS / EKS | Run containers | ECS is AWS's own scheduler, EKS is managed Kubernetes; both can run on Fargate with no servers to manage |
| S3 | Stores any file | Images, backups, logs, static websites |
| RDS | Managed relational database | A normal app with tables and joins |
| DynamoDB | Key-value database that stays fast at any size | You always look data up by key |
| VPC | Your private network | Anything that shouldn't be on the public internet |
| IAM | Decides who can do what | Users, roles and policies |
| Route 53 | DNS, the internet's phone book | Domain names, health checks, routing around failures |
| CloudFront | Content close to your users | Speeding up a website or API worldwide |
| Elastic Load Balancing | Spreads the traffic | ALB for HTTP routing, NLB for raw TCP and UDP |
| SQS | A queue for messages | One part of the app hands work to another |
| SNS | Push notifications | One message to many subscribers |
| API Gateway | Front door for APIs | Keys, throttling and authorization |
| CloudWatch | Logs, metrics and alarms | Seeing what broke |
| Bedrock | AI models by API | Using models from several providers through one API |
| KMS | Encryption keys | Controlling who can encrypt and decrypt |
| Secrets Manager | Stores passwords and API keys | Secrets that should rotate |
| Cognito | User sign-in | Sign-up and sign-in for your own app's users |
| CloudFormation | Infrastructure as code | Building all of the above from files (CDK if you'd rather write TypeScript or Python) |

Video version: https://www.youtube.com/shorts/KhEHRrl6Hnw
