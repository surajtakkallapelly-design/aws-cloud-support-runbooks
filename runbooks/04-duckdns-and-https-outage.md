# Runbook 04: Dynamic DNS (DuckDNS) & HTTPS Outage Recovery

## Symptom
- Custom domain (`https://<subdomain>.duckdns.org`) times out or points to an old server after an EC2 stop/start cycle.

## Step-by-Step Resolution

### 1. Fetch the New EC2 Public IP
```bash
NEW_IP=$(aws ec2 describe-instances \
  --instance-ids <INSTANCE_ID> \
  --region <REGION> \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)
echo "New IP: $NEW_IP"
```

### 2. Update DuckDNS Record
```bash
curl -s "https://www.duckdns.org/update?domains=<SUBDOMAIN>&token=<DUCKDNS_TOKEN>&ip=${NEW_IP}"
```
- Expected output: `OK`.
- `KO` means the subdomain or token is incorrect.

### 3. Verify DNS Propagation & Live HTTPS Response
```bash
curl -sI "https://<SUBDOMAIN>.duckdns.org" | head -n 5
```
- Confirm `HTTP/2 200` (or `HTTP/1.1 200 OK`).
- If local DNS still caches the old IP, test directly against the new IP:
  ```bash
  curl -sI --resolve <SUBDOMAIN>.duckdns.org:443:${NEW_IP} "https://<SUBDOMAIN>.duckdns.org" | head -n 5
  ```

### 4. If HTTPS Fails (`502` or Connection Refused)
1. SSH into the EC2 instance and check reverse proxy status (Nginx/Caddy).
2. Confirm the backend app process is listening on its internal port.
3. Confirm TLS certificates are valid and not blocked on port `80`/`443`.
