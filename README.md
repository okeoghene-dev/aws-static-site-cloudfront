# AWS Static Site Delivery with CloudFront and S3

## Project Overview

Migrated an existing GitHub Pages portfolio site to AWS, delivering it
globally via Amazon CloudFront with enforced HTTPS, private S3 origin
access, and real-time CloudWatch monitoring.

This project demonstrates that static websites do not need servers.
The entire delivery infrastructure is serverless — content sits in S3,
gets cached at CloudFront edge locations worldwide, and serves users
from the nearest geographic node. The portfolio is now served from
the Lagos, Nigeria CloudFront edge location (LOS50-P3) for Nigerian
users — eliminating the latency of fetching content from a distant
origin server.

---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

---

## Architecture Overview

```
User Browser
    ↓
CloudFront Edge Location (LOS50-P3 — Lagos, Nigeria for Nigerian users)
HTTPS enforced — HTTP automatically redirected
Content served from cache (Hit from cloudfront)
    ↓ (Cache Miss only — first request or expired cache)
S3 Bucket Origin (cdn-s3bucket-test — us-east-1)
Private — accessible only via OAC signed requests from CloudFront
    ↓
CloudWatch Dashboard + Alarms
Real-time monitoring of requests, errors, and data transfer
```

---

## Infrastructure Components

### S3 Bucket (cdn-s3bucket-test)
Stores all static website files — HTML, CSS, images, and JavaScript.
Configured with:
- All public access blocked — bucket is completely private
- Static website hosting enabled
- Bucket versioning enabled
- Server-side encryption (AES-256) enabled at rest
- Bucket policy allowing only CloudFront to read objects via OAC

### CloudFront Distribution
Global CDN serving the portfolio from 400+ edge locations worldwide.
Key configuration:
- Origin: S3 REST endpoint (not website endpoint) for OAC compatibility
- Origin Access Control (OAC) — replaces the legacy OAI method
- Viewer protocol policy: Redirect HTTP to HTTPS
- Default root object: index.html
- Custom error responses: 403 and 404 mapped to error.html
- Price class: All edge locations

### Origin Access Control (OAC)
OAC is the modern replacement for Origin Access Identity (OAI).
It signs every request CloudFront makes to S3 using AWS SigV4,
ensuring S3 only accepts requests that genuinely originate from
this specific CloudFront distribution. Direct S3 access from
any other source returns AccessDenied.

### CloudWatch Monitoring
Custom dashboard (edge-site-dashboard) with three widgets:
- Requests to CloudFront — total traffic volume
- BytesDownloaded — data served to users
- 4xx and 5xx Error Rate — client and server error visibility

Two alarms configured:
- cloudfront-5xx-alarm: fires when 5xx error rate exceeds 1%
- cloudfront-4xx-alarm: fires when 4xx error rate spikes

---

## Security Design

### Why the S3 Website Endpoint Was Not Used
AWS recommends the S3 website endpoint for CloudFront origins
serving static sites. This project uses the S3 REST endpoint
instead for a specific security reason:

| | S3 Website Endpoint | S3 REST Endpoint (chosen) |
|---|---|---|
| HTTPS to origin | No | Yes |
| OAC support | No | Yes |
| Bucket must be public | Yes | No |
| Security posture | Weaker | Stronger |

Using the REST endpoint with OAC keeps the bucket completely
private — nobody can bypass CloudFront and access S3 directly.

### HTTPS Enforcement
All HTTP requests are automatically redirected to HTTPS at the
CloudFront layer. The site uses CloudFront's default SSL
certificate covering the cloudfront.net domain.

For production with a custom domain, an ACM certificate would
be attached to the distribution — ACM certificates for CloudFront
must be requested in us-east-1 regardless of origin region.

### Encryption at Rest
S3 server-side encryption (AES-256) confirmed in response headers:
X-Amz-Server-Side-Encryption: AES256

---

## Testing and Validation

### Cache Hit Confirmation
Browser developer tools confirmed CloudFront edge caching working:

| Header | Value | Meaning |
|---|---|---|
| X-Cache | Hit from cloudfront | Content served from edge cache |
| X-Amz-Cf-Pop | LOS50-P3 | Lagos Nigeria edge location |
| Age | 1171 | Cached at edge for 1171 seconds |
| Server | AmazonS3 | Origin confirmed as S3 |
| X-Amz-Server-Side-Encryption | AES256 | Encrypted at rest |

### HTTPS Redirect Confirmed
Navigating to http://do22e1gghdbw2.cloudfront.net automatically
redirects to https://do22e1gghdbw2.cloudfront.net with no
user action required.

### Before and After — Bucket Policy Diagnosis
During initial setup the CloudWatch dashboard captured a 4xx
error rate spike at 08:12 — 100% of requests returning
AccessDenied. This was diagnosed as a missing S3 bucket policy.
Once the OAC bucket policy was applied, the error rate dropped
immediately to 0% and requests began serving correctly.

This demonstrated the value of CloudWatch monitoring in real
time — the dashboard made the problem immediately visible and
the fix verifiable.

### Error Page Handling
Custom error responses configured in CloudFront:
- HTTP 403 from S3 mapped to error.html with 404 response code
- HTTP 404 mapped to error.html with 404 response code

This ensures users see a friendly error page rather than
raw XML AccessDenied responses from S3.

---

## Key Learnings

### OAC vs OAI
Origin Access Identity (OAI) was the original CloudFront
method for private S3 access. AWS replaced it with Origin
Access Control (OAC) which uses AWS Signature Version 4
signing — stronger, more flexible, and supports additional
S3 use cases including SSE-KMS encrypted buckets. Always
use OAC for new distributions.

### REST Endpoint vs Website Endpoint
The S3 website endpoint does not support OAC and requires
the bucket to be publicly accessible. The REST endpoint
keeps the bucket private and supports OAC — the correct
choice for any security-conscious architecture.

### Lagos Edge Location (LOS50-P3)
CloudFront confirmed serving requests from the Lagos,
Nigeria edge location. This is a significant real-world
benefit for Nigerian users — content is served locally
rather than from a distant region, reducing latency
substantially. AWS has been expanding its African edge
presence and this confirms active PoP coverage in Lagos.

### Default Root Object vs Index Document
S3 static website hosting has its own index document
setting. CloudFront has a separate Default root object
setting. Both must be configured correctly — the S3
setting handles subfolder routing, the CloudFront setting
handles the root URL. Missing the CloudFront setting
causes the root URL to return AccessDenied even when
the bucket policy is correct.

### 5xx vs 4xx Monitoring
5xx errors indicate infrastructure failure — CloudFront
cannot reach the origin or the origin is returning errors.
4xx errors indicate client or configuration issues —
missing files, access denied, or invalid requests.
Monitoring both gives complete visibility: 5xx for
infrastructure health, 4xx for security and content
integrity.

---

## Well Architected Framework Mapping

| Pillar | Implementation |
|---|---|
| Security | S3 bucket private, OAC signed requests, HTTPS enforced, AES-256 encryption at rest |
| Reliability | 400+ CloudFront edge locations — no single point of failure, no server to go down |
| Performance Efficiency | Content cached at nearest edge location — Lagos users served from LOS50-P3 |
| Cost Optimization | No EC2 instances, no servers — pay only for S3 storage and CloudFront data transfer |
| Operational Excellence | CloudWatch dashboard, 5xx and 4xx alarms, before/after error diagnosis documented |
| Sustainability | No idle server resources — serverless delivery eliminates over-provisioned compute |

---

## Known Limitations and Future Improvements

| Limitation | Future Improvement |
|---|---|
| No custom domain | Register domain, configure Route 53 Alias record to CloudFront |
| CloudFront default certificate only | Add ACM certificate in us-east-1 for custom domain HTTPS |
| No WAF | Add AWS WAF to CloudFront for application layer protection |
| Standard logging not available on free tier | Enable access logging when upgraded for full request audit trail |
| Cache hit rate widget needs enhanced monitoring | Enable CloudFront enhanced monitoring for granular cache metrics |

---

## Cost

| Resource | Cost |
|---|---|
| S3 storage | Free Tier — 5GB free |
| S3 PUT requests (uploads) | Free Tier — 2,000 PUT requests free |
| CloudFront data transfer | Free Tier — 1TB/month free for 12 months |
| CloudFront HTTPS requests | Free Tier — 10 million requests/month free |
| CloudWatch dashboard | Free Tier — 3 dashboards free |
| CloudWatch alarms | Free Tier — 10 alarms free |

**Total: $0 — deployed entirely within AWS Free Tier**

---

## Tear Down Order

1. Disable CloudFront distribution (wait for status to change)
2. Delete CloudFront distribution
3. Delete S3 bucket objects
4. Delete S3 bucket
5. Delete CloudWatch dashboard and alarms

---

## Technologies Used

Amazon S3 · Amazon CloudFront · Origin Access Control (OAC) ·
AWS Certificate Manager (ACM — documented, not implemented) ·
Amazon Route 53 (documented, not implemented) ·
Amazon CloudWatch · Amazon SNS

---

## Related Projects

- [Project 1 — Two-Tier Web Infrastructure](https://github.com/okeoghene-dev/aws-two-tier-web-infrastructure)
- [Project 2 — CloudFormation IaC](https://github.com/okeoghene-dev/aws-cloudformation-two-tier-infra)
- [Project 3 — Automation and Monitoring](https://github.com/okeoghene-dev/aws-automation-monitoring)
- [Project 4 — Disaster Recovery](https://github.com/okeoghene-dev/aws-disaster-recovery)
- [Project 5 — HA Auto Scaling Architecture](https://github.com/okeoghene-dev/aws-ha-auto-scaling-architecture)

---

## Author

**Okeoghene Esosuakpo**
Solutions Architect | okeoghene-dev.github.io
github.com/okeoghene-dev
