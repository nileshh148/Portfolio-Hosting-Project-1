# Deployment guide

This guide documents the deployment pattern used by this project: a private S3 bucket as the origin and CloudFront as the HTTPS delivery layer.

> AWS console labels can change. Confirm each setting in your own account before applying it.

## 1. Prepare the website files

Make sure the site has an entry point named `index.html` and that its CSS, JavaScript and image paths resolve correctly. The website source is maintained separately at https://github.com/nileshh148/nileshcloud.github.io.

## 2. Create and prepare the S3 bucket

1. Create an S3 bucket in the intended AWS Region.
2. Keep **Block all public access** enabled.
3. Upload the website files to the bucket.
4. Do not add a public-read ACL or public bucket policy.

For this architecture, the bucket is an object origin. You do not need to enable the S3 static website hosting endpoint.

## 3. Create the CloudFront distribution

1. Create a CloudFront distribution.
2. Select the S3 bucket itself as the origin (the S3 REST endpoint), not the S3 website endpoint.
3. Create or select an Origin Access Control (OAC).
4. Configure the origin to use OAC and sign origin requests.
5. Set the default root object to `index.html`.
6. Configure the viewer protocol policy to redirect HTTP to HTTPS.
7. Create the distribution and wait for deployment.

## 4. Authorize CloudFront in the bucket policy

Use the policy generated or recommended by the CloudFront console when possible. Check that it grants the CloudFront service principal permission to read objects and scopes access using the exact distribution ARN in the `AWS:SourceArn` condition.

Do not copy a policy with a placeholder distribution ID into production. Do not broaden the permission to all principals.

## 5. Test the deployment

Open the CloudFront domain using HTTPS. Confirm the home page and its assets load. Use the test checklist in [testing-and-validation.md](testing-and-validation.md).

## 6. Publish an update

After uploading changed files to S3, request a CloudFront invalidation for the affected paths if cached content is still being served. For a small portfolio update, `/*` is simple but invalidates the entire distribution; use narrower paths when practical.

## Important

- OAC works with an S3 bucket origin, not the S3 website endpoint.
- Keep the bucket private and avoid public-read permissions.
- Do not store AWS credentials or private keys in this repository.
- Verify actual configuration in the AWS console; this document is not proof that every optional setting is enabled.
