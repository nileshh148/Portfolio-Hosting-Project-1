# Project evidence screenshots

Add genuine screenshots from your own AWS account and browser after completing the checks. This folder is intentionally not populated with fabricated or illustrative screenshots.

Suggested evidence:

1. CloudFront distribution overview showing the deployed distribution (redact account-specific identifiers if desired).
2. CloudFront origin configuration showing the S3 origin and OAC.
3. S3 Block Public Access configuration.
4. S3 bucket policy showing the CloudFront-restricted access (hide account details if preferred).
5. Browser view of the live portfolio over HTTPS.
6. Terminal output from the `curl -I` validation.
7. A successful CloudFront invalidation, if performed.

Before committing, remove or obscure account IDs, personal email addresses, resource identifiers you do not want public, and any sensitive information. Never include access keys, secret keys, session tokens or private keys.

Use descriptive filenames such as `cloudfront-overview.png` and `https-validation.png`.
