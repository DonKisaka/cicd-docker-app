# cicd-docker-app

A simple Express.js app that demonstrates a CI/CD pipeline using GitHub Actions, Docker, AWS ECR, and EC2.

**Pipeline flow:**
- **Pull Request → `main`** — installs, tests, and verifies the Docker image builds (no deploy)
- **Merge to `main`** — tests, pushes image to ECR, and deploys to EC2 via SSH

---

## Project Structure

```
cicd-docker-app/
├── src/
│   ├── index.js            # Express app
│   └── index.test.js       # Jest tests
├── .github/
│   ├── actions/
│   │   └── build-docker/
│   │       └── action.yml  # Composite: ECR login → build → push
│   └── workflows/
│       ├── _build.yml      # Reusable: install, test, expose image tag
│       ├── ci.yml          # PR: build + docker check, no deploy
│       └── deploy.yml      # main: build → ECR push → EC2 deploy
├── Dockerfile
├── .dockerignore
└── package.json
```

---

## One-time AWS Setup

### 1. Create an ECR repository

```bash
aws ecr create-repository --repository-name cicd-docker-app --region us-east-1
```

### 2. Launch an EC2 instance (free tier)

- AMI: **Amazon Linux 2023** (or Ubuntu 24.04)
- Instance type: **t2.micro** (free tier)
- Security group: open port **22** (SSH) and port **80** (HTTP)
- Download the `.pem` key pair — you'll need it for the GitHub secret below

### 3. Install Docker on the EC2 instance

SSH into your instance, then run:

```bash
# Amazon Linux 2023
sudo dnf update -y
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
# Log out and back in for the group change to take effect
```

### 4. Set up OIDC trust between GitHub Actions and AWS

This lets GitHub Actions assume an IAM role without storing long-lived AWS keys.

**a) Create the OIDC provider in IAM** (one-time per AWS account):

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

**b) Create an IAM role** with this trust policy (replace `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_USERNAME/YOUR_REPO_NAME:*"
        }
      }
    }
  ]
}
```

**c) Attach this permissions policy to the role:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## GitHub Secrets to Add

Go to your repo → **Settings → Secrets and variables → Actions** and add:

| Secret name     | Value                                                               |
|-----------------|---------------------------------------------------------------------|
| `AWS_ROLE_ARN`  | `arn:aws:iam::YOUR_ACCOUNT_ID:role/YOUR_ROLE_NAME`                  |
| `EC2_HOST`      | The public IP or DNS of your EC2 instance                           |
| `EC2_SSH_KEY`   | The **contents** of your `.pem` file (paste the whole thing)        |

---

## Local Development

```bash
npm install
npm run dev      # if you add nodemon, otherwise:
node src/index.js

npm test         # run Jest tests
docker build -t cicd-docker-app .
docker run -p 3000:3000 cicd-docker-app
```

---

## What to try next

- Add a **CloudFront distribution** in front of the EC2 instance
- Add a **staging environment** that deploys on PRs to a `staging` branch
- Replace the EC2 SSH deploy with **ECS Fargate** — no more managing servers
- Add **Trivy** image scanning to the push job to catch vulnerabilities before deploy
