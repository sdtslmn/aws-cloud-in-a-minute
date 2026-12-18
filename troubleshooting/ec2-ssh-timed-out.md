# EC2 SSH connection timed out: checklist

A timeout means packets never arrive. "Permission denied" is a different problem (keys or user name).

- [ ] **Security group.** Allow inbound TCP 22 from your current public IP, not from everywhere. Your IP may have changed.
- [ ] **Public IP.** The instance needs a public IPv4 address or an Elastic IP, unless you connect through a VPN or bastion.
- [ ] **Route table.** The subnet's route table needs `0.0.0.0/0` pointing at an internet gateway, and the gateway must be attached to the VPC.
- [ ] **Network ACL.** NACLs are stateless. Allow inbound 22 and outbound ephemeral ports 1024 to 65535.
- [ ] **Instance is running and healthy.** Check both status checks in the console. A failed system or instance check means the OS isn't answering.
- [ ] **Firewall on the instance.** `iptables`, `ufw` or Windows Firewall may block 22. Check the console output or use another way in.
- [ ] **SSH isn't listening.** Check that `sshd` is running and on port 22, or on the port you specified.
- [ ] **Your own network.** Some office and public networks block outbound port 22. Try another network or a phone hotspot.
- [ ] **Connect without SSH.** Use Session Manager from Systems Manager. It needs the SSM agent, an instance role with `AmazonSSMManagedInstanceCore`, and a path to the SSM endpoints. No inbound port is required.
- [ ] **EC2 Instance Connect.** For a quick browser session, check that the instance supports it and that the security group allows the service's address range.
