# Your Lambda is in a public subnet. Why can't it reach the internet?

**Question.** Your Lambda function is attached to a VPC, in a public subnet with a route to an internet gateway. It still can't reach the internet. Why?

![Lambda, NAT gateway and VPC endpoint](../images/lambda-public-subnet.jpg)

**Answer.** A Lambda function connected to a VPC only gets private IP addresses, even in a public subnet. An internet gateway only works for resources with a public IP. No public IP, no internet.

**Wrong answers people give**

- "The security group blocks it." Outbound is allowed by default, and fixing the security group won't give the function a public IP.
- "The internet gateway is broken." It works fine for everything that has a public IP.

**Fix**

1. Put the function in private subnets.
2. Route those subnets' outbound traffic (0.0.0.0/0) to a NAT gateway in a public subnet.
3. If the function only needs AWS services such as S3 or DynamoDB, use a gateway VPC endpoint instead. It's free, and the traffic never leaves AWS's network.

Full guide: https://awscloudinaminute.substack.com/p/nat-gateway-vs-vpc-endpoints

Source: AWS Lambda Developer Guide, "Enable internet access for VPC-connected Lambda functions".
