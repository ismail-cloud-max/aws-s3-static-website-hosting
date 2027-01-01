# AWS Static Website Hosting Using Amazon S3

## Project Overview

Designed and deployed a personal portfolio website using Amazon Simple Storage Service (Amazon S3) static website hosting.

The project demonstrates the configuration of an S3 bucket, static website hosting, bucket-level access permissions, public read-only access through a bucket policy, and S3 Versioning.

## Architecture

![AWS S3 Architecture](architecture/aws-s3-architecture.png)

**Architecture flow:**

User Browser → Internet (HTTP) → Amazon S3 → Portfolio Website

## AWS Services Used

- **Amazon S3:** Stores and hosts the static website files.
- **AWS IAM / S3 Bucket Policy:** Controls access to website objects through resource-based permissions.
- **S3 Versioning:** Maintains previous versions of uploaded objects.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3
- AWS Management Console
- GitHub

## Project Implementation

### 1. S3 Bucket Creation
Created an S3 bucket to store the portfolio website files.

### 2. Website File Upload
Uploaded the website source files:
- index.html
- style.css
- script.js

### 3. Static Website Hosting
Enabled static website hosting and configured `index.html` as the index document.

### 4. Public Access Configuration
Updated the bucket's Block Public Access settings to allow the public-read bucket policy.

### 5. Bucket Policy Configuration
Configured a bucket policy granting public read-only access (`s3:GetObject`) to website objects.

### 6. S3 Versioning
Enabled bucket versioning to preserve previous versions of objects and support recovery.

### 7. Website Testing
Accessed the S3 website endpoint and verified that the portfolio website and its resources loaded successfully.

## Project Screenshots

### S3 Bucket
![S3 Bucket](screenshots/01-s3-bucket.png)

### Static Website Hosting
![Static Website Hosting](screenshots/02-static-website-hosting.png)

### Bucket Policy
![Bucket Policy](screenshots/03-bucket-policy.png)

### S3 Versioning
![S3 Versioning](screenshots/04-versioning.png)

### Live Website
![Live Portfolio Website](screenshots/05-live-website.png)

## Key Learnings

- Understanding Amazon S3 and static website hosting.
- Configuring bucket permissions and public access.
- Writing and understanding S3 bucket policies.
- Understanding resource-based access control.
- Enabling S3 Versioning.
- Deploying and testing a static website on AWS.

## Security Considerations

- Public access is restricted to object read operations through the bucket policy.
- No AWS credentials or sensitive information are stored in the repository.
- S3 static website endpoints support HTTP, not HTTPS.
- Public website content is accessible to anyone with the website endpoint.

## Cost Management

This was implemented as a hands-on learning project. AWS resources were used for deployment and testing. Project files, screenshots and documentation are preserved in GitHub so the implementation can be reviewed independently of the running AWS environment.

## Author

**Mohamed Ismail**

Cloud & DevOps Enthusiast

- GitHub: https://github.com/ismail-cloud-max
- LinkedIn: https://www.linkedin.com/in/mohamed-ismail-cloud/

---

*This project was developed for practical learning and hands-on experience with AWS cloud infrastructure.*
