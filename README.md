
# KubeFlowOps – ECR Image Push & EKS Deployment

## Overview
This project demonstrates how to:
- Build Docker image
- Push image to AWS ECR
- Deploy to Amazon EKS
- Perform Rolling Updates
- Rollback safely

Architecture:
Developer → Docker → ECR → EKS → LoadBalancer → Users
