# GitHub Branch Based Deployment 

Scenario Different branches must deploy to different environments. 

## Objective 
- Configure Jenkins pipeline for branch-based deployment. 

## Requirements 
- dev test environment 
- main production environment 
- Docker build and deployment 

## Deliverables 
  - Jenkinsfile 
  - Deployment documentation

# Architecture (Simple Flow)
  GitHub Push → Jenkins (Webhook)
             ↓
       Detect Branch
             ↓
     Build + Docker Image
             ↓
     Deploy based on branch


VS Code → GitHub → Jenkins → Docker Desktop