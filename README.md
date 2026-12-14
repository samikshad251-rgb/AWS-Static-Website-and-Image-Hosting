# AWS Static Website and Image Hosting

An introductory AWS cloud project demonstrating static website hosting and image storage using Amazon S3.

---

## 1. Project Overview

This was my first introductory project in AWS Cloud Computing, developed to understand the fundamentals of cloud storage, object permissions and static website hosting.

The project involved hosting a static website using Amazon Simple Storage Service (S3) by uploading website files and configuring the required static website hosting settings.

Additionally, a separate S3 bucket was used to store images, with bucket permissions configured to make selected images publicly accessible.

This project provided hands-on exposure to AWS S3 and the fundamentals of hosting and managing static web content on the cloud.

## 2. Objectives

- Understand the fundamentals of AWS S3.
- Create and configure S3 buckets.
- Upload website files to Amazon S3.
- Configure static website hosting.
- Store images in S3 buckets.
- Configure bucket permissions for selected publicly accessible images.
- Understand basic cloud storage and access management.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Amazon S3 | Cloud object storage |
| S3 Static Website Hosting | Hosting static website files |
| S3 Bucket Policies | Managing access permissions |

## 4. Project Implementation

### 4.1 S3 Bucket Creation
- Created an Amazon S3 bucket for static website hosting.
- Configured the required bucket settings.
- Uploaded the website files to the bucket.

### 4.2 Static Website Hosting
- Enabled static website hosting in the S3 bucket properties.
- Configured the website index document.
- Set the required access permissions.
- Accessed the hosted website through the S3 website endpoint.

### 4.3 Image Hosting Using S3
- Created an S3 bucket for image storage.
- Uploaded image files to the bucket.
- Configured bucket policies to allow public access to selected images.
- Verified image accessibility through their object URLs.

## 5. Architecture / Workflow

Website Files → Amazon S3 Bucket → Static Website Hosting → Website Endpoint → User Browser

Image Files → Amazon S3 Bucket → Bucket Policy → Public Image URLs → Website / Browser

## 6. Key Learnings

- Understanding cloud computing and AWS fundamentals.
- Creating and managing S3 buckets.
- Hosting static websites using Amazon S3.
- Understanding object storage and website endpoints.
- Configuring bucket policies and access permissions.
- Understanding public and private access to cloud storage.

## 7. Project Significance

This project served as my first practical introduction to AWS and cloud-based deployment.

It helped establish a foundation in cloud storage, website hosting and access management, which I later applied while working on more advanced AWS and NGINX deployment projects.

## 8. Future Scope

- Integrate Amazon CloudFront for content delivery.
- Configure HTTPS using CloudFront.
- Explore automated website deployment.
- Implement more advanced S3 access controls and security practices.

---

**Project Type:** Introductory AWS Cloud Project

**Domain:** Cloud Computing | AWS | Cloud Storage

**Primary Services:** Amazon S3, Static Website Hosting, Bucket Policies
