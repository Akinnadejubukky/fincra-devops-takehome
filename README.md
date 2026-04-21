# DevOps Take Home – Fincra

## Overview

This project demonstrates a simple Infrastructure as Code (IaC) workflow using AWS CDK, along with a minimal Python application.

The application outputs:

> Hello, from Fincra!

---

## Project Structure

- `app/` – contains the application logic
- `cdk/` – defines AWS infrastructure using CDK
- `.github/` – CI/CD workflows
- `Dockerfile` – containerizes the application
- `docker-compose.yml` – local container orchestration
- `Makefile` – helper commands
- `README.md` – documentation

---

## Prerequisites

- Python 3.x
- AWS CLI configured
- AWS CDK installed
- Docker (optional)

---

## Running the Application Locally

```bash
python3 app/main.py
```

Expected output:

```
Hello, from Fincra!
```

---

## Deployment

Bootstrap (first time only):

```bash
cdk bootstrap
```

Deploy infrastructure:

```bash
cdk deploy
```

---

## Cleanup

To avoid incurring AWS charges:

```bash
cdk destroy
```

---

## Approach

- Used AWS CDK for Infrastructure as Code to ensure repeatable deployments
- Created IAM user and configured AWS CLI for secure access
- Structured project to separate application logic from infrastructure
- Kept the application minimal to focus on deployment workflow

---

## Improvements (Given More Time)

- Expose the application via HTTP (API Gateway / Load Balancer)
- Add CI/CD pipeline (GitHub Actions)
- Implement proper logging and monitoring
- Apply least-privilege IAM policies instead of full admin access

---

## Notes

This implementation focuses on clarity, simplicity, and reproducibility of deployment.
