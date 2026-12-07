# Secure Static Portfolio Hosting on AWS

A static portfolio website hosted on Amazon S3 and delivered globally through Amazon CloudFront over HTTPS.

**Live website:** https://d6qe3s081j6qp.cloudfront.net  
**Website source:** https://github.com/nileshh148/nileshcloud.github.io

## Project overview

This project demonstrates how to publish a static website using an S3 bucket as a private origin and CloudFront as the public content-delivery layer. The S3 bucket is not intended to be accessed directly by anonymous visitors. CloudFront accesses the origin using Origin Access Control (OAC).

## Architecture

```mermaid
flowchart LR
    A[Website visitor] -->|HTTPS request| B[Amazon CloudFront]
    B -->|Signed origin request via OAC| C[Private Amazon S3 bucket]
    C -->|Website files| B
    B -->|Cached HTTPS response| A
```

See [architecture/architecture.mmd](architecture/architecture.mmd) for the editable diagram source.

## AWS services and concepts

| Service / concept | Purpose |
|---|---|
| Amazon S3 | Stores static website assets such as HTML, CSS, JavaScript and images |
| Amazon CloudFront | Delivers content through a CDN and provides the public HTTPS endpoint |
| Origin Access Control (OAC) | Allows CloudFront to securely request objects from the private S3 origin |
| S3 Block Public Access | Helps prevent public bucket access |
| AWS Billing / Cost Explorer | Used to review and monitor service costs |

## Implementation summary

1. Created an S3 bucket for the static site files.
2. Kept S3 Block Public Access enabled so the bucket was not made publicly readable.
3. Uploaded the static website assets to S3.
4. Created a CloudFront distribution with the S3 bucket as its origin.
5. Configured Origin Access Control for requests from CloudFront to S3.
6. Configured the bucket policy to allow the intended CloudFront distribution to read the required objects.
7. Set the default root object to `index.html` and tested the CloudFront HTTPS URL.
8. Used a CloudFront invalidation when updated content needed to be served.

The intended design uses the S3 REST origin with OAC, not the S3 static website hosting endpoint.

## Repository map

- `architecture/` — architecture diagram source.
- `docs/deployment-guide.md` — deployment sequence and configuration notes.
- `docs/security-design.md` — security decisions and verification points.
- `docs/testing-and-validation.md` — practical test checklist and evidence log.
- `docs/cost-management.md` — cost awareness and cleanup checklist.
- `screenshots/` — guidance for adding genuine project evidence.
- `website/` — pointer to the separate website source repository.

## Validation

Use the checklist in [docs/testing-and-validation.md](docs/testing-and-validation.md) to verify the live endpoint, HTTPS response, website assets and private-origin behaviour. Add screenshots of your own AWS console and terminal results to the screenshots folder; no sample screenshots are presented as actual evidence.

## Security notes

- Keep S3 Block Public Access enabled.
- Use OAC with a bucket policy scoped to the intended CloudFront distribution.
- Do not publish access keys, private keys, account credentials or sensitive account details.
- Review the live AWS configuration before making claims about optional features such as WAF, access logging, CI/CD or infrastructure as code. They are not claimed as part of this project.

## Cost awareness

CloudFront and S3 usage can incur charges depending on traffic, storage, requests and current AWS pricing. Budget alerts notify you; they do not automatically cap spending. Review [docs/cost-management.md](docs/cost-management.md) and check the AWS Billing console for actual usage.

## What this project demonstrates

- Static website hosting with an S3 origin.
- CDN-based delivery using CloudFront.
- Private-origin access using OAC.
- Basic AWS security configuration and validation.
- Cache behaviour and content invalidation.
- Cost awareness when operating cloud resources.

## Author

**Nilesh Mandal**  
[GitHub](https://github.com/nileshh148) · [LinkedIn](https://www.linkedin.com/in/nileshmandal08)
