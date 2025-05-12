[Home](Home) | [Challenges and Solutions](Challenges-and-Solutions)

# Cloud Deployment

This section outlines the full cloud deployment of HealthBot using AWS services including EC2, S3, and Amplify.

---

## Server Configuration (EC2 + Flask)

### EC2 Setup
- Launch an EC2 instance (Ubuntu 20.04 LTS recommended).
- Install Python 3.6+, Flask, and all required libraries (nltk, keras, etc.).
- Run the Flask app on `0.0.0.0:5000` to accept external traffic.

### Security Group Settings
- Open TCP port `5000` in the instance’s security group for web traffic.

### Application Hosting
- The Flask backend handles intent classification, NLP processing, and responds to frontend requests.

---

## Static Hosting with Amazon S3

### Use Case
- Hosts static assets of the frontend (HTML, CSS, JS files for the chat UI).
- Delivers faster content and separates concerns from backend logic.

### Setup
1. Create an S3 bucket (enable public access or use Amplify).
2. Upload frontend build files to the bucket.
3. Enable static website hosting in the bucket settings.
4. Optionally configure a custom error/index document (`index.html`, `error.html`).
5. Use the S3-generated website URL or connect via a custom domain.

---

## Frontend Deployment with AWS Amplify

### Use Case
- Automates deployment of frontend hosted on GitHub.
- Useful for CI/CD (auto-deploy when frontend code changes).

### Setup
1. Connect your GitHub repository to AWS Amplify.
2. Select the branch with your frontend code.
3. Configure build settings (e.g., install dependencies, build script).
4. Amplify auto-builds and deploys updates from GitHub.
5. You get a hosted HTTPS frontend URL like:  
   `https://main.d2xxyz123.amplifyapp.com`

### Integration
- The frontend app uses JavaScript (e.g., `fetch()`) to interact with the Flask API hosted on EC2.

---

## Final Architecture Summary

| Component | Service Used | Role |
|----------|---------------|------|
| Flask API | EC2 | Backend processing, NLP, ML inference |
| Static Frontend | S3 / Amplify | Web UI for HealthBot |
| DNS/Domain | Route 53 (optional) | Custom domain for frontend or backend |
| Networking | Security Groups | Allows controlled access to backend |

---

## Access Example

- **Frontend (Amplify)**: [`https://main.d2xxyz123.amplifyapp.com`](https://master.d1r0r6cdqohl.amplifyapp.com/)
- **Backend (EC2)**: `hhttp://3.128.33.43/`

