# Testing and validation

Use this checklist to collect real evidence from the deployed project. Record the date, result and any relevant screenshot after running each test.

**Live endpoint:** https://d6qe3s081j6qp.cloudfront.net

## Test checklist

| Test | How to test | Expected result |
|---|---|---|
| CloudFront website | Open the live endpoint in a browser | Portfolio home page loads |
| HTTPS | Open the endpoint with `https://` | Secure HTTPS connection succeeds |
| HTTP redirect | Try the same hostname with `http://` | Redirects to HTTPS if viewer protocol policy is configured accordingly |
| Response headers | Run `curl -I https://d6qe3s081j6qp.cloudfront.net` | Successful HTTP response and CloudFront-related headers |
| Static assets | Inspect the browser Network tab | CSS, JavaScript and images load without unexpected 4xx/5xx errors |
| Private S3 origin | Try the S3 object URL without authorization | Direct anonymous object access is denied |
| Content update | Change a harmless test asset, upload it, then invalidate the relevant path | Updated content appears after distribution propagation |

## Command-line check

```bash
curl -I https://d6qe3s081j6qp.cloudfront.net
```

For a particular asset, use its real path:

```bash
curl -I https://d6qe3s081j6qp.cloudfront.net/path/to/asset
```

## Evidence log

Fill this in after performing the checks. Do not mark a test as passed solely because it appears in the expected-results column.

| Date | Test | Actual result | Evidence file |
|---|---|---|---|
| YYYY-MM-DD | CloudFront HTTPS page | Pending verification | — |
| YYYY-MM-DD | Response headers | Pending verification | — |
| YYYY-MM-DD | Static assets | Pending verification | — |
| YYYY-MM-DD | Direct S3 access denied | Pending verification | — |
| YYYY-MM-DD | Cache invalidation/update | Pending verification | — |

## Troubleshooting hints

- **403 from CloudFront:** check the S3 bucket policy, OAC configuration, object key and distribution deployment status.
- **404 for the home page:** check that `index.html` exists at the expected origin path and the default root object is configured.
- **Old content appears:** check cache behaviour and invalidate the relevant path.
- **Broken images or CSS:** inspect asset paths and browser Network tab; paths are often case-sensitive.

Save genuine, redacted screenshots in the `screenshots/` directory.
