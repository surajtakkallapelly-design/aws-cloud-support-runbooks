# Runbook 02: S3 Access Denied (`403`) & CORS Errors

## Symptom
- File upload/download fails with `403 Forbidden` or `AccessDenied`.
- Browser console reports: `Access to fetch at 'https://<bucket>.s3...amazonaws.com/...' has been blocked by CORS policy`.

## Step-by-Step Resolution

### 1. Check IAM Role / User Permissions
Verify the calling identity has the required S3 actions (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`) on `arn:aws:s3:::<bucket-name>/*` (note the `/*` for object-level actions).

### 2. Check Block Public Access & Bucket Policy
For private storage buckets (like encrypted file vaults using pre-signed URLs):
- Keep **Block all public access = ON**.
- Do **not** make the bucket public; instead, generate short-lived **pre-signed URLs** from the backend.

### 3. Verify S3 CORS Configuration (for Direct Browser Uploads)
If the frontend uploads directly to S3 via pre-signed `PUT` URLs, the bucket CORS rules must allow the frontend origin and `PUT` method:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "HEAD"],
    "AllowedOrigins": ["https://your-domain.example.com"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

Check current CORS config via CLI:
```bash
aws s3api get-bucket-cors --bucket <BUCKET_NAME>
```

### 4. Check Pre-Signed URL Expiration & Clock Skew
- Pre-signed URLs expire after their configured `ExpiresIn` window.
- Ensure the server clock is synced via NTP; large clock skew causes `RequestTimeTooSkewed` `403` errors.
