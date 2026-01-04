# Lessons Learned – AWS S3 Static Website Project

## Technical Learnings
- Amazon S3 can host static websites without any servers
- Static website hosting uses a special S3 website endpoint
- Bucket policies control public access, not IAM users
- `index.html` and `error.html` must be explicitly configured
- S3 object URLs and website endpoints behave differently

---

## Security Observations
- Making S3 public is risky if not controlled properly
- Public access should be temporary and well-documented
- Production setups should restrict S3 access behind CloudFront

---

## Common Mistakes Avoided
- Forgetting to disable “Block all public access”
- Using object URL instead of website endpoint
- Missing bucket policy for public reads

---

## Next Improvements
- Add CloudFront for CDN and HTTPS
- Enable SSL using AWS Certificate Manager
- Restrict direct S3 access using Origin Access Control
- Add AWS WAF for basic security rules
