# Production-Ready CI/CD DevOps Workflow for Full-Stack Blog App

This project demonstrates a complete DevOps pipeline to build, test, and deploy a full-stack blog application using modern CI/CD practices.

## 🔧 Tech Stack

- **Frontend:** Minimal React via CDN (static)
- **Backend:** Node.js + Express
- **CI/CD:** Jenkins, GitHub
- **Containerization:** Docker, Docker Compose
- **Web Server:** NGINX (Reverse Proxy)
- **Deployment:** AWS EC2
- **Monitoring:** Node Exporter, Grafana

## ⚙️ Key Features

- End-to-end CI/CD automation with Jenkins pipelines
- Dockerized frontend and backend
- Jenkinsfile to build, test, and push Docker images
- Automatic deployment to AWS EC2 via SSH and Docker Compose
- NGINX reverse proxy to serve the frontend and route API traffic
- Basic system monitoring with Node Exporter + Grafana

## 📁 Project Structure

```
.
├── client/                 # Static frontend (index.html + app.js)
├── server/                 # Node.js backend
├── nginx/                 # NGINX reverse proxy config
├── monitoring/            # Monitoring config files (placeholders)
├── Dockerfile.client
├── Dockerfile.server
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

## 🚀 Getting Started (Local with Docker Compose)

Requirements: Docker & Docker Compose

```bash
git clone <repo-url>
cd ci-cd-blog-devops-project
docker-compose up --build
```

- Frontend: http://localhost (served by nginx container)
- Backend API: http://localhost/api/posts

## 📬 Author

**Vansh Malhotra**
https://github.com/vanshm21
