# ContainerHub 🚀

A DevOps project where I took an open-source MERN e-commerce application and built production-grade cloud infrastructure around it — containerizing all three services, deploying on Azure Kubernetes Service, and automating the entire release pipeline with Azure DevOps CI/CD.

The app itself is a 3-tier e-commerce platform (client, server, MongoDB). My work was everything around it: Docker, Kubernetes, Helm, and the pipeline.

---

## What I built

- Containerized all 3 services (client, server, database) using Docker
- Pushed images to Azure Container Registry (ACR)
- Deployed on AKS using Kubernetes manifests — Deployments, ConfigMaps, Ingress, and HPA
- Set up a 4-stage CI/CD pipeline in Azure DevOps: build → scan → push → deploy
- Debugged real deployment failures across networking and config layers
- Documented the full Kubernetes architecture

---

## Tech & Tools

- **Containerization** — Docker, Docker Compose
- **Orchestration** — Kubernetes (AKS), Helm
- **Cloud** — Azure Kubernetes Service, Azure Container Registry
- **CI/CD** — Azure DevOps Pipelines
- **Config** — Kubernetes ConfigMaps, Ingress Controller, HPA
- **App Stack** — MERN (MongoDB, Express, React, Node.js)

---

## Repo structure

```
ContainerHub/
├── client/               # React frontend
├── server/               # Node.js + Express backend
├── k8s/                  # Kubernetes manifests (my work)
│   ├── client-deployment.yml
│   ├── server-deployment.yaml
│   ├── mongodb.yaml
│   ├── configmap-server.yml
│   └── ingress.yaml
└── docker-compose.yml    # Local multi-container setup
```

---

## CI/CD Pipeline

The Azure DevOps pipeline runs automatically on every push:

```
1. Build    → builds Docker images for client and server
2. Scan     → security scan on images before pushing
3. Push     → pushes tagged images to Azure Container Registry
4. Deploy   → applies Kubernetes manifests to AKS cluster
```

---

## Kubernetes setup

Each service runs as an independent deployment on AKS:

- **client-deployment.yml** — React frontend deployment + service
- **server-deployment.yaml** — Node.js backend deployment + service
- **mongodb.yaml** — MongoDB deployment with persistent volume
- **configmap-server.yml** — environment config for the server (no hardcoded secrets)
- **ingress.yaml** — routes external traffic to the right service

---

## Running locally with Docker Compose

```bash
git clone https://github.com/ananyasaxena13/ContainerHub---AKS-Hosted-E-Commerce-Platform.git
cd ContainerHub---AKS-Hosted-E-Commerce-Platform
```

Create a `.env` file in `/server`:
```
MONGO_URI=your_mongo_uri
JWT_SECRET=your_secret
```

```bash
docker-compose build
docker-compose up
```

App runs at `http://localhost:3000`

---

Built by [Ananya Saxena](https://github.com/ananyasaxena13)
