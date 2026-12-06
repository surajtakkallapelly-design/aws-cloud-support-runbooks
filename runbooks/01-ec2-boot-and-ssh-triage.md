# Runbook 01: EC2 Boot, Status Check & SSH Triage

## Symptom
- Web application hosted on EC2 stops responding (`ERR_CONNECTION_TIMED_OUT` or `502 Bad Gateway`).
- `ssh` hangs or returns `Permission denied (publickey)`.

## Quick Diagnostic Flow

### 1. Verify Instance State & Public IP
If an EC2 instance without an Elastic IP is stopped and started, **its public IPv4 address changes**.

```bash
aws ec2 describe-instances \
  --instance-ids <INSTANCE_ID> \
  --region <REGION> \
  --query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress,InstanceType]' \
  --output table
```

- **If `stopped`:** Start the instance and wait until `running`:
  ```bash
  aws ec2 start-instances --instance-ids <INSTANCE_ID> --region <REGION>
  aws ec2 wait instance-running --instance-ids <INSTANCE_ID> --region <REGION>
  ```
- **If `running` with a new IP:** Update your DNS record (e.g., Route 53 or DuckDNS) to point to the new IP.

### 2. Check EC2 System & Instance Status Checks
```bash
aws ec2 describe-instance-status \
  --instance-ids <INSTANCE_ID> \
  --region <REGION>
```
- **System status check failed:** Underlying AWS hardware issue — stop and start the instance (moves it to healthy host).
- **Instance status check failed:** OS/network inside the VM — check EC2 Serial/System Log or reboot.

### 3. Verify Security Group Rules
Ensure inbound rules allow:
- Port `443` (HTTPS) / `80` (HTTP) from `0.0.0.0/0` (for public web apps)
- Port `22` (SSH) from your trusted IP only (not `0.0.0.0/0` in production)

### 4. Fix SSH Key Permissions (macOS / Linux)
```bash
chmod 400 /path/to/key.pem
ssh -i /path/to/key.pem ubuntu@<PUBLIC_IP>
```

## Escalation Criteria
Escalate to infrastructure/networking if both status checks pass, security groups allow traffic, and the application service (`systemd` / `pm2` / `docker`) is still crashing on startup.
