# AssumeRole AccessDenied: checklist

Two policies must both allow it: the caller's permissions and the role's trust policy.

- [ ] **Trust policy doesn't name the caller.** On the role, check `Principal`. It must list the account, user or role that is calling. A role ARN in `Principal` must exist exactly as written.
- [ ] **Caller has no `sts:AssumeRole`.** The calling identity needs permission to assume that exact role ARN. Within one account the trust policy can be enough when it names the role or user directly, but across accounts both sides must allow it.
- [ ] **Typo or wrong account in the role ARN.** Copy the ARN from the console instead of typing it.
- [ ] **External ID mismatch.** If the trust policy has an `sts:ExternalId` condition, the caller must send the same value.
- [ ] **MFA condition.** If the trust policy requires MFA, the call must include the MFA serial and code.
- [ ] **Other conditions.** Check `aws:SourceIp`, `aws:PrincipalOrgID`, tags and session-name conditions in the trust policy.
- [ ] **Service control policy.** An SCP in AWS Organizations can deny `sts:AssumeRole` even when both policies allow it.
- [ ] **Permissions boundary.** A boundary on the caller or the role limits what is allowed.
- [ ] **Role chaining.** When one assumed role assumes another, the session is limited to one hour.
- [ ] **Wrong region or endpoint.** If a region is disabled in the account, STS calls to it fail. Use the global endpoint or an enabled region.
- [ ] **Find the exact reason.** Look at the CloudTrail event for `AssumeRole` and read the error message. It often names the policy type that blocked the call.
