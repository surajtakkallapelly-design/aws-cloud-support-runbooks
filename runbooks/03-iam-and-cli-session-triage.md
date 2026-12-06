# Runbook 03: IAM Permissions & AWS CLI Session Expired

## Symptom
- CLI fails with `Your session has expired. Please reauthenticate using 'aws login'.`
- API calls return `UnauthorizedOperation` or `AccessDeniedException`.

## Step-by-Step Resolution

### 1. Check Active Identity & Profile
Always confirm which AWS account, IAM entity, and profile are active before running changes:

```bash
aws sts get-caller-identity --profile <PROFILE_NAME>
aws configure list-profiles
```

### 2. Refresh Short-Term Session (`aws login`)
With AWS CLI `>= 2.32.0`, use browser-based `aws login` for short-term, auto-rotating credentials (valid up to 12 hours) instead of long-lived static access keys:

```bash
aws login --profile <PROFILE_NAME>
aws sts get-caller-identity --profile <PROFILE_NAME>
```

### 3. Troubleshoot `AccessDenied`
1. **Explicit Deny:** Check SCPs (Organizations), IAM Permission Boundaries, or Resource Policies for an explicit `Deny` (overrides any `Allow`).
2. **Region Restriction:** Confirm the `--region` flag matches where the resource lives (e.g., `eu-north-1` vs `us-east-1`).
3. **Least Privilege:** Request only the specific action and resource ARN needed rather than `*` admin access.
