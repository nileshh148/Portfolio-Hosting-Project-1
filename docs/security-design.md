# Security design

## Intended security model

The website is publicly viewable through CloudFront, while the S3 origin is intended to remain private.

| Control | Why it matters | What to verify |
|---|---|---|
| S3 Block Public Access | Reduces the risk of accidental public bucket exposure | All relevant block-public-access settings remain enabled |
| CloudFront Origin Access Control | Lets CloudFront make authenticated requests to the S3 origin | Distribution origin uses OAC and signs requests |
| Restricted S3 bucket policy | Limits object-read permission to the intended CloudFront distribution | Principal is CloudFront service principal and SourceArn matches the distribution |
| HTTPS for viewers | Encrypts traffic between visitors and CloudFront | HTTP requests redirect to HTTPS and HTTPS works |
| Credential hygiene | Prevents accidental exposure of account access | No access keys, secret values or private keys are committed |

## Request path

1. A visitor requests the public CloudFront URL over HTTPS.
2. CloudFront serves a cached object when available.
3. When CloudFront needs an object from S3, OAC signs the origin request.
4. The bucket policy authorizes the intended CloudFront distribution to read the object.

## Review checklist

- [ ] S3 Block Public Access is enabled.
- [ ] No unintended public bucket policy or public object ACL exists.
- [ ] CloudFront uses the S3 REST origin and OAC.
- [ ] Bucket policy is scoped to the correct distribution ARN.
- [ ] Viewer requests use HTTPS.
- [ ] No secrets or private credentials are stored in GitHub.

## Scope and limitations

This document describes the intended design and the core controls relevant to the project. It does not claim that AWS WAF, signed viewer URLs, application authentication, access logging, automated security scanning or continuous deployment have been implemented. Only list additional controls after configuring and verifying them in the AWS account.
