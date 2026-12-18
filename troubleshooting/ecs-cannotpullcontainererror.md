# ECS CannotPullContainerError: checklist

Read the full message in the stopped task's details. It usually says which of these it is.

- [ ] **Image URI or tag is wrong.** Check the account ID, region, repository and tag. A tag that doesn't exist gives "not found".
- [ ] **Task execution role.** The role named in `executionRoleArn` needs ECR pull permissions: `ecr:GetAuthorizationToken`, `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer`. The managed policy `AmazonECSTaskExecutionRolePolicy` covers them.
- [ ] **Private subnet with no route out.** Fargate tasks in a private subnet need a NAT gateway, or VPC endpoints for `ecr.api`, `ecr.dkr` and an S3 gateway endpoint, because image layers come from S3.
- [ ] **Endpoint security group.** The security group on the interface endpoints must allow inbound 443 from the task.
- [ ] **Endpoint policy or private DNS off.** Turn on private DNS for the interface endpoints, and check that any endpoint policy allows the pull.
- [ ] **Public subnet without a public IP.** In a public subnet, the task needs "assign public IP" turned on to reach ECR without NAT.
- [ ] **Image in another account or region.** Cross-account pulls need a repository policy that allows the role. Cross-region pulls work, but the URI must use that region.
- [ ] **Docker Hub rate limit.** Anonymous pulls are limited. Store credentials in Secrets Manager and reference them, or mirror the image into ECR.
- [ ] **Architecture mismatch.** Check the task's `runtimePlatform`: an arm64 image won't run on X86_64.
- [ ] **Very large image or timeouts.** Check for a slow path to the registry and for a task that stops before the pull finishes.
