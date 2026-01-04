# AWS Static Website Hosting using Amazon S3

## Overview
This project demonstrates how to host a static website using Amazon S3.
The website serves HTML content directly from S3 without any servers,
showcasing a simple, cost-effective, and highly available cloud solution.

This is the foundation project of my AWS portfolio and will be enhanced
further with CloudFront, HTTPS, and WAF in the next phase.

---

## Architecture
- User accesses website via S3 static website endpoint
- Amazon S3 stores and serves static files (HTML)
- Public read access is controlled using an S3 bucket policy

---

## AWS Services Used
- Amazon S3

---

## What Problem This Solves
For static websites (portfolio sites, landing pages, documentation),
running servers is unnecessary and expensive.
Amazon S3 allows hosting static content with:
- High availability
- Infinite scalability
- Very low cost
- Minimal operational overhead

---

## Security Considerations
- Public read access is enabled using a bucket policy
- No IAM credentials or secrets are exposed
- Direct S3 public access will be **restricted in the next phase**
  using CloudFront and Origin Access Control (OAC)

---

## Cost Estimation
- Amazon S3 usage is within the AWS Free Tier for low traffic
- Cost is negligible (storage + GET requests)

---

## How to Reproduce
1. Create an S3 bucket with a globally unique name
2. Disable "Block all public access"
3. Enable static website hosting
4. Upload `index.html` and `error.html`
5. Add a public bucket policy to allow `s3:GetObject`
6. Access the website using the S3 website endpoint

---

## Lessons Learned
- How S3 static website hosting works internally
- Difference between S3 object URL and website endpoint
- Importance of bucket policies for access control
- Why static websites do not require EC2 or servers
