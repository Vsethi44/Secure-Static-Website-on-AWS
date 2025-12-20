# Production Static Website Hosting on AWS with CI/CD Automation


## Project Overview

This project demonstrates how to host a secure, production-ready static website on AWS using Amazon S3 and CloudFront, and how to automate deployments using AWS CodePipeline.
The website is delivered globally through CloudFront, the S3 bucket remains private, and every code change pushed to GitHub is automatically deployed.

![Architecture Diagram](screenshots/Architecture%20Diagram.png)

## How the Project Works

1. The user accesses the website using the CloudFront distribution URL.

2. Amazon CloudFront serves the content from the nearest edge location for fast and secure delivery.

3. CloudFront securely retrieves static website files from a private Amazon S3 bucket using Origin Access Control (OAC).

4. The source code is maintained in a GitHub repository.

5. Whenever changes are pushed to GitHub, AWS CodePipeline automatically triggers the deployment process.

6. CodePipeline deploys the updated files to the S3 bucket.

7. CloudFront then serves the latest version of the website to users.

## Tech Stack 

Amazon S3 – Static website storage
Amazon CloudFront – CDN for global content delivery
AWS CodePipeline – CI/CD automation
AWS IAM – Secure access and roles
GitHub – Source code repository
HTML / CSS – Static website content

## Setup Steps (High Level)

1️⃣ Create an S3 Bucket

- Create an S3 bucket with any unique name.

- A random bucket name is used because a custom domain is not required; the website is accessed via the CloudFront default domain.

- Block Public Access is kept enabled since traffic is served through CloudFront.

- All other settings are left as default.

![S3 Bucket](screenshots/1-S3%20bucket.png)
![S3 Bucket Created](screenshots/2-S3%20bucket%20created.png)

2️⃣ Enable Static Website Hosting

-Open the bucket → Properties tab.

- Enable Static website hosting.

- Set index.html as the index document.

- Optionally configure an error document.

![Editing Bucket Properties](screenshots/3-Editing%20bucket%20properties.png)
![Bucket Website Endpoint](screenshots/4-Bucket%20website%20endpoint.png)

Accessing the bucket website endpoint shows a permission error, which is expected because public access is disabled.

![Objects Uploaded](screenshots/5-%20Objects%20Uploaded.png)

3️⃣ Configure CloudFront Distribution

- Navigate to CloudFront → Create distribution.

- Select the appropriate plan.

- Provide a distribution name.

- Set the origin type to Amazon S3 and select the previously created bucket.

- Ignore the informational message about the S3 website endpoint, as CloudFront with OAC works with the S3 bucket endpoint.

- Leave “Allow private S3 bucket access to CloudFront (Recommended)” enabled.

![CloudFront Select Plan](screenshots/6-Cloudfront%20select%20plan.png)
![CloudFront Distribution Profile](screenshots/7-Cloudfront%20distribution%20profile.png)
![CloudFront Specify Origin](screenshots/8-Cloudfront%20specify%20origin.png)
![Allow Private S3 Access](screenshots/9-Allow%20private%20s3%20bucket%20access.png)
![CloudFront Distribution Created](screenshots/10-Cloudfront%20distribution%20created%20.png)

Note:
Some options such as SSL certificate configuration and OAC setup are not explicitly prompted in the new AWS UI because they are automatically handled by AWS using default best practices.

4️⃣ Access the Website

- Open the CloudFront distribution domain in the browser.

- The static website is now live.

![CloudFront Website Output](screenshots/11-Cloudfront-website-output.png)

## CI/CD Flow (CodePipeline)

5️⃣ Create CodePipeline

- Go to CodePipeline → Create pipeline.

- Select Build custom pipeline.

- Name the pipeline and keep Execution mode = Queued.

- Create a new service role.

- In Advanced settings, use the default artifact store and AWS-managed encryption key.

![Pipeline Creation Options](screenshots/12-Pipeline%20Creation%20Options.png)
![Pipeline Configuration Settings](screenshots/13-Pipeline%20Configuration%20Settings.png)

6️⃣ Configure Source Stage (GitHub)

- Select GitHub (via GitHub App) as the source provider.

- Create a new GitHub connection.

- Install the GitHub App and authorize repository access.

- Select the required repository and default branch.

![Creating GitHub Connection](screenshots/14-Creating%20GitHub%20Connection.png)
![Installing GitHub App](screenshots/15-Installing%20GitHub%20App%20for%20CodePipeline.png)
![Source Stage Configuration](screenshots/16-Source%20Stage%20Configuration%20(GitHub%20Repository).png)

7️⃣ Deploy Stage

- Skip the build and test stage (static website does not require build steps).

- Add a deploy stage with Amazon S3 as the provider.

- Select the website bucket.

- Enable Extract file before deploy.

![Deploy Stage Configuration](screenshots/17-Deploy%20Stage%20Configuration%20(Amazon%20S3).png)
![Successful Pipeline Execution](screenshots/18-Successful%20Pipeline%20Execution%20(Source%20to%20Deploy).png)

8️⃣ Verify Auto Deployment

- Modify index.html in the GitHub repository.

- Commit and push the changes.

- CodePipeline automatically triggers and deploys the update.

![Pipeline Auto Trigger](screenshots/19-Automatic%20Pipeline%20Trigger%20After%20GitHub%20Commit.png)
![Updated Website Content](screenshots/20-Updated%20Website%20Content%20via%20CI-CD%20Pipeline.png)

✅ Key Outcomes

- Secure static website hosting on AWS

- Private S3 bucket with CloudFront access

- Global content delivery with low latency

- Automated CI/CD pipeline using GitHub and CodePipeline

- Hands-on understanding of real-world Cloud & DevOps workflows

## Author

Name: Vishawnath Sethi

Role: Aspiring Cloud & DevOps Engineer

Project Type: Hands-on Cloud & DevOps Project