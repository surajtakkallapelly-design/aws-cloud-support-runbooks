# AWS Cloud Support Runbooks

A practical collection of step-by-step cloud troubleshooting runbooks, incident checklists, and diagnostic commands designed for **Cloud Support Associates**, **Technical Support Engineers**, and **Operations Teams** working with AWS.

Built from hands-on experience operating production AWS workloads (EC2, S3, IAM, DuckDNS + HTTPS) and backed by **AWS Certified Cloud Practitioner** and **AWS Academy Cloud Operations** training.

---

## Runbook Index

| Runbook | Common Symptom | Key Services |
| :--- | :--- | :--- |
| [01 — EC2 Boot & SSH Triage](./runbooks/01-ec2-boot-and-ssh-triage.md) | Instance unreachable, SSH timeout, or status check failed | EC2, Security Groups, VPC |
| [02 — S3 Access Denied & CORS](./runbooks/02-s3-access-denied-and-cors.md) | `403 AccessDenied` or browser upload blocked by CORS | S3, IAM, Bucket Policies |
| [03 — IAM & CLI Session Expired](./runbooks/03-iam-and-cli-session-triage.md) | `ExpiredToken` / `Session has expired` / `AccessDenied` | IAM, AWS STS, AWS CLI v2 |
| [04 — DuckDNS & HTTPS Outage](./runbooks/04-duckdns-and-https-outage.md) | Site down after EC2 restart or SSL certificate error | EC2 Public IP, DNS, Caddy/Nginx |

## Incident Triage Checklist

Before escalating any cloud incident:
1. **Confirm Scope:** Is it affecting one user, one region, or all traffic?
2. **Check Service Health:** Verify AWS Health Dashboard for regional issues.
3. **Check Recent Changes:** Was the instance restarted (new public IP), or was a policy/security group edited?
4. **Verify Identity & Region:** Confirm `aws sts get-caller-identity` and `--region` match the target resource.
5. **Document & Communicate:** Log root cause, fix applied, and customer-safe summary.

---

## Author
**Suraj Takkallapelly** — B.Tech IT (2027), Anurag University  
AWS Certified Cloud Practitioner | AWS Academy Cloud Operations  
[LinkedIn](https://www.linkedin.com/in/ACoAAGqT1bsBGfH_ao3BLfmz7QPEV2kShxFqBO0)
