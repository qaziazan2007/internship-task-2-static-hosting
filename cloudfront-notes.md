# Amazon CloudFront – CDN and Security

## 1. Introduction
Amazon CloudFront is a Content Delivery Network (CDN) that delivers website content to users with low latency.

## 2. Origin
The origin is the original location where website files are stored, such as an Amazon S3 bucket.

## 3. Edge Locations
Edge locations are geographically distributed locations that deliver cached content closer to users.

## 4. Caching
Caching temporarily stores frequently requested content to improve loading speed and reduce requests to the origin.

## 5. Distribution
A CloudFront distribution controls how content is delivered to users. It includes origin and caching configurations.

## 6. Origin Access Control (OAC)
OAC allows CloudFront to access a private S3 bucket securely without making the bucket publicly accessible.

## 7. Security Features
- HTTPS: Protects communication between users and CloudFront.
- AWS WAF: Helps filter unwanted or malicious web requests.
- AWS Shield: Helps protect applications against Distributed Denial of Service (DDoS) attacks.
- Private S3 origin: Prevents visitors from directly accessing the S3 bucket.

## 8. Common Security Threats
- DDoS attacks: Large volumes of traffic can disrupt website availability.
- Unauthorized access: Users may access resources without permission.
- Data exposure: Incorrect permissions can expose private files.
- Web attacks: Malicious requests can target web applications.

## 9. Benefits
- Faster content delivery.
- Reduced load on the origin server.
- Improved availability.
- Additional security options.

## 10. Architecture
User → CloudFront → Private S3 Bucket

CloudFront retrieves authorized website content from S3 and delivers it to visitors.

## Conclusion
Amazon CloudFront improves content delivery performance and provides security features that help protect websites and their origins.
