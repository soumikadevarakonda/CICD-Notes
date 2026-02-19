# 🛠 DevOps Quick Reference

Personal notes + commands from my DevOps learning journey.

Modules:
- Git
- Jenkins
- Docker
- Kubernetes

---

# 🔹 Module 1 – GIT

## Core Concepts
- VCS = Version Control System
- Local / Centralized / Distributed
- CI/CD basics

## Setup
```bash
git init
git config --global user.name "YourName"
git config --global user.email "you@email.com"
```

## Basic Workflow
```bash
git status
git add .
git commit -m "message"
git branch -M main
git remote add origin <repo-url>
git push -u origin main
```

## Branching
```bash
git branch b1
git checkout b1
git checkout -b newbranch
git merge branchname
git branch -d branchname
git push origin --delete branchname
```

## History & Debugging
```bash
git log
git log --oneline
git diff
git show <commit-id>
git revert <commit-id>
```

## Tags
```bash
git tag V1.0
git tag -a V1.0 -m "Version 1"
git push origin --tags
```

---

# 🔹 Module 2 – Jenkins

## What It Does
- CI = Build
- CD = Deploy
- Automates everything

## Architecture
- Master (Controller)
- Agent (Node)

## Requirements
- Java
- Maven
- Node
- Tomcat

## Common Flow
1. Pull from Git
2. Build (Maven / npm)
3. Test
4. Deploy

## AWS Setup (High Level)
- EC2
- RDS (MySQL)
- Security Group (Required ports open)
- Elastic IP

---

# 🔹 Module 3 – Docker

## Core Idea
Package app + dependencies → Image → Run as Container

## Commands
```bash
docker build -t image-name .
docker run -p 8080:8080 image-name
docker ps
docker images
docker stop <container-id>
docker rm <container-id>
docker rmi <image-id>
```

## Docker Hub
```bash
docker tag image localname/reponame:tag
docker push localname/reponame:tag
docker pull localname/reponame:tag
```

## Docker Compose
```bash
docker-compose up -d
docker-compose down
```

Volume example:
```yaml
volumes:
  mysql_data:
```

---

# 🔹 Module 4 – Kubernetes (K8s)

## Why
Docker manages containers.  
K8s manages many containers intelligently.

## Commands
```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get services
kubectl delete all --all
```

## Helm
```bash
helm create chart-name
helm install release-name .
helm uninstall release-name
```

---

# 🔁 CI/CD Reminder

Push → Build → Test → Deploy  
Automate everything.  
Manual = future pain.

---

# 🧠 Mental Model

Git → Version control  
Jenkins → Automation  
Docker → Packaging  
K8s → Orchestration  
AWS → Infrastructure  

---

# ⚡ When Confused

1. Check logs  
2. Check ports  
3. Check environment variables  
4. Check Docker container  
5. Check security groups (AWS)  
6. Restart only after thinking  

---

Last Updated: 2025  
Status: Work in Progress 🚀
