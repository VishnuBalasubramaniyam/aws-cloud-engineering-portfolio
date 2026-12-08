
# Amazon S3 – Static Website Hosting

## 1. Project Overview
This project demonstrates static website hosting using Amazon Simple Storage Service (Amazon S3).

## 2. Project Objectives
- Create and configure an Amazon S3 bucket.
- Upload website files to the S3 bucket.
- Configure static website hosting.
- Configure bucket permissions for public website access.
- Enable bucket versioning and explore object versions.

## 3. AWS Services Used
- Amazon S3
- S3 Bucket Policy
- S3 Static Website Hosting
- S3 Versioning
- Default Server-Side Encryption (SSE-S3)

## 4. Implementation Details

### 4.1 Bucket Creation
Created an S3 bucket in the Asia Pacific (Mumbai) region (ap-south-1).

### 4.2 Website File Upload
Uploaded the following website files:
- index.html
- style.css
- logo.png
- assets/

### 4.3 Static Website Hosting
Enabled static website hosting and configured index.html as the index document.

### 4.4 Bucket Permissions
Configured public access settings and a bucket policy to allow public GetObject access for website objects.

### 4.5 Versioning
Enabled bucket versioning to maintain and explore different object versions.

### 4.6 Encryption
Used default Amazon S3 server-side encryption (SSE-S3).

## 5. Learning Outcomes
- Understanding Amazon S3 bucket management.
- Hosting static websites using S3.
- Configuring bucket policies and permissions.
- Understanding object versioning.
- Learning basic S3 security configurations.

## 6. Conclusion
This project provided practical experience in Amazon S3 bucket creation, static website hosting, access configuration, versioning, and encryption.

## 7. Security Note
Public bucket access was configured for this educational demonstration. Public access should be carefully restricted and reviewed before production use.
