# 📸 CollegeMine — Photography Static Portfolio Website

This is a clean, responsive static photography website featuring portfolio displays. It is configured with an automated **CI/CD Deployment Pipeline using GitHub Actions** to deploy directly to **AWS S3** on code pushes.

---

## 🚀 CI/CD Pipeline Setup (AWS S3 Static Hosting)

Follow these step-by-step instructions to configure your AWS account and link it to GitHub for real-time automated deployments.

### Step 1: Create and Configure an AWS S3 Bucket

1. Log in to the [AWS Management Console](https://aws.amazon.com/).
2. Open the **Amazon S3** console and click **Create bucket**.
3. Choose a unique **Bucket name** (e.g. `collegemine-portfolio-site`).
4. **Disable** the option *Block all public access* (untick it). Check the acknowledgment box warning that assets will become public.
5. Keep other defaults and click **Create bucket**.
6. Open your new bucket, go to the **Properties** tab:
   * Scroll down to **Static website hosting** and click **Edit**.
   * Select **Enable**.
   * For **Index document**, type `index.html`.
   * Click **Save changes**. Note down the **Bucket website endpoint URL** shown at the bottom.
7. Go to the **Permissions** tab:
   * Scroll to **Bucket policy** and click **Edit**.
   * Paste the following policy JSON (replace `YOUR_BUCKET_NAME` with your actual bucket name):
     ```json
     {
         "Version": "2012-10-17",
         "Statement": [
             {
                 "Sid": "PublicReadGetObject",
                 "Effect": "Allow",
                 "Principal": "*",
                 "Action": "s3:GetObject",
                 "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
             }
         ]
     }
     ```
   * Click **Save changes**. Your bucket is now configured to serve index.html to the public!

---

### Step 2: Create an AWS IAM Deployment User

To allow GitHub Actions to securely copy files into your bucket, create a scoped API key:

1. Open the **IAM (Identity and Access Management)** console.
2. Go to **Users** and click **Create user**.
3. Type a name (e.g., `github-actions-s3-deployer`) and click **Next**.
4. Select **Attach policies directly** and click **Create policy**.
5. Choose **JSON** editor and paste the following policy (replace `YOUR_BUCKET_NAME` with your actual bucket name):
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Action": [
                   "s3:PutObject",
                   "s3:GetObject",
                   "s3:DeleteObject",
                   "s3:ListBucket"
               ],
               "Resource": [
                   "arn:aws:s3:::YOUR_BUCKET_NAME",
                   "arn:aws:s3:::YOUR_BUCKET_NAME/*"
               ]
           }
       ]
   }
   ```
6. Click **Next**, name the policy (e.g., `S3DeployPolicy`), and click **Create policy**.
7. Go back to the User Creation tab, refresh policies list, search for `S3DeployPolicy`, check it, and click **Next** ➔ **Create user**.
8. Open your new user (`github-actions-s3-deployer`), go to the **Security credentials** tab:
   * Scroll to **Access keys** and click **Create access key**.
   * Choose **Command Line Interface (CLI)**, accept the warning, and click **Next**.
   * Copy the **Access key ID** and **Secret access key**. **Keep these safe!**

---

### Step 3: Configure GitHub Secrets

1. Open your code repository on GitHub.
2. Go to **Settings** (gear icon) ➔ **Secrets and variables** (in the sidebar) ➔ **Actions**.
3. Click **New repository secret** and add the following keys:
   * Name: `AWS_ACCESS_KEY_ID` ➔ Value: *(Your IAM Access Key ID)*
   * Name: `AWS_SECRET_ACCESS_KEY` ➔ Value: *(Your IAM Secret Access Key)*
   * Name: `AWS_S_BUCKET` ➔ Value: `AWS_S3_BUCKET` ➔ Value: *(Your AWS S3 Bucket Name)*
   * Name: `AWS_REGION` ➔ Value: *(Your AWS Bucket Region, e.g. `us-east-1` or `ap-south-1`)*

---

### Step 4: Push to Git to Deploy

1. Initialize git in your local project folder (`d:\projects\collegemine`):
   ```bash
   git init
   git add .
   git commit -m "feat: add real s3 actions deployment pipeline"
   ```
2. Link your local project to your GitHub repository and push:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git branch -M main
   git push -u origin main
   ```
3. Open the **Actions** tab in your GitHub repository page. You will see the **Deploy Photography Site to AWS S3** workflow running live.
4. Once completed, refresh your **S3 Bucket website endpoint URL** to see your photography portfolio live on the internet!
