# Kak Ana Bakery: static website on AWS
Practice project with a made-up business.

<img width="1920" height="720" alt="image" src="https://github.com/user-attachments/assets/ebe99333-e798-4827-924b-1c90d39f05e8" />


## Problem
A small bakery needs a cheap menu page with HTTPS and no server to manage.

## Design
Visitor → CloudFront → private S3 bucket (OAC/Origin Access Control)

## Why these services
- S3 + CloudFront: I chose S3 + CloudFront because the business only needs a static site, and this is cheaper and easier to run. S3 stores the files, while CloudFront caches them and provides HTTPS, so visitors get a secure connection.
- Why not EC2: EC2 would also work, but it takes more time to set up and manage, and it costs money the whole time it's running, even for a simple static site.

## Steps I took
1. Create S3 Bucket and keep the access private.
2. Create CloudFront and specify the origin (S3)
3. Wait for it to launch 
4. Visit the site
