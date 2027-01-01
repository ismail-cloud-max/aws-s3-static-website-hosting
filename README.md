# AWS Static Website Hosting Using Amazon S3

## Project Overview

Designed and deployed a personal portfolio website using Amazon Simple Storage Service (Amazon S3) static website hosting.

This project demonstrates practical AWS knowledge, including S3 bucket configuration, static website hosting, public access management, bucket policies and S3 Versioning.

## Architecture Diagram

![AWS S3 Architecture](architecture/AWS_%20S3_%20Static_%20Website_%20Architecture.png)

**Architecture Flow:**

User Browser → Internet (HTTP) → Amazon S3 → Portfolio Website

## AWS Services Used

- **Amazon S3:** Stores and hosts static website files.
- **AWS IAM / S3 Bucket Policy:** Manages resource-based access permissions.
- **S3 Versioning:** Preserves previous versions of objects for recovery.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3
- AWS Management Console
- Git and GitHub

## Project Implementation

### 1. S3 Bucket Creation
Created an Amazon S3 bucket to store the personal portfolio website files.

### 2. Website File Upload
Uploaded the following website files into the S3 bucket:

- index.html
- style.css
- script.js

### 3. Static Website Hosting
Enabled S3 static website hosting and configured `index.html` as the index document.

### 4. Public Access Configuration
Updated the bucket's Block Public Access settings to permit the public-read bucket policy.

### 5. Bucket Policy Configuration
Created a bucket policy granting public read-only access using the `s3:GetObject` permission.

### 6. S3 Versioning
Enabled S3 Versioning to maintain previous versions of uploaded website objects.

### 7. Website Deployment and Testing
Accessed the S3 static website endpoint and verified that the portfolio website, styling and navigation worked correctly.

## Project Screenshots

### 1. S3 Bucket Configuration

![S3 Bucket](screenshots/01-s3-bucket.png)

### 2. Static Website Hosting

![Static Website Hosting](screenshots/02-static-website-hosting.png)

### 3. S3 Bucket Policy

![S3 Bucket Policy](screenshots/03-bucket-policy.png)

### 4. S3 Versioning

![S3 Versioning](screenshots/04-versioning.png)

### 5. Live Portfolio Website

![Live Portfolio Website](screenshots/05-live-website.png)

## Key Learnings

- Understanding Amazon S3 and static website hosting.
- Configuring S3 bucket permissions and public access.
- Creating and understanding bucket policies.
- Implementing resource-based access control.
- Enabling S3 Versioning.
- Deploying and testing a static website using AWS.

## Security Considerations

- Configured public access only for website object reading.
- Used the `s3:GetObject` permission instead of granting write or delete access.
- Avoided storing AWS credentials or sensitive information in the repository.
- S3 static website endpoints use HTTP and do not provide HTTPS directly.
- Public website objects are accessible to anyone.

## Cost Management

This project was created as a hands-on AWS learning exercise. The website source code, configuration evidence, screenshots and documentation are preserved in GitHub.

AWS resources can be cleaned up after testing to avoid unnecessary ongoing charges. The GitHub repository preserves the implementation for future reference.

## Author

**Mohamed Ismail**

Cloud & DevOps Enthusiast

- GitHub: [ismail-cloud-max](https://github.com/ismail-cloud-max)
- LinkedIn: [Mohamed Ismail](https://www.linkedin.com/in/mohamed-ismail-cloud/)

---

*Developed as a practical learning project to gain hands-on experience with Amazon Web Services and cloud infrastructure.*
