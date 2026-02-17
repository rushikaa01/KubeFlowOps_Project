
# Setup Guide

## Build Docker Image
docker build -t myapp:v1 .

## Run locally
docker run -d -p 8080:80 myapp:v1

## Login to ECR
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com

## Tag Image
docker tag myapp:v1 <account>.dkr.ecr.<region>.amazonaws.com/webapp:v1

## Push Image
docker push <account>.dkr.ecr.<region>.amazonaws.com/webapp:v1

## Connect to EKS
aws eks update-kubeconfig --name <cluster> --region <region>

## Deploy
kubectl apply -f k8s/

## Rolling Update
kubectl set image deployment/webapp webapp=<image:v2>

## Rollback
kubectl rollout undo deployment/webapp
