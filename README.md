# Deploy Node.js App on Kubernetes with Minikube

## 📌 Overview
This project demonstrates deploying a simple Node.js application to a **local Kubernetes cluster** using **Minikube**.  
The application is containerized using Docker and exposed via a Kubernetes **NodePort Service**, making it accessible from a browser.

## 📂 Project Structure

node-k8s-task/
│
├── index.js                  # Main Node.js application
├── package.json              # Project dependencies & scripts
├── package-lock.json         # Auto-generated dependency lock file
├── Dockerfile                # Docker image build instructions
├── deployment.yaml           # Kubernetes Deployment configuration
├── service.yaml              # Kubernetes Service configuration
├── README.md                 # Project documentation
└── node-k8s-app-browser.png  # Screenshot showing Minikube URL & app output


## 🛠 Tech Stack
- **Node.js** (Express.js)
- **Docker**
- **Kubernetes** (Minikube)
- **kubectl CLI**

## 🚀 Steps to Run Locally

### 1️⃣ Prerequisites
Ensure the following are installed:
- Node.js & npm  
- Docker Desktop (running)  
- Minikube  
- kubectl CLI  

### 2️⃣ Build and Deploy

#### **Start Minikube**
```bash
minikube start

Connect to Minikube’s Docker
Windows (Command Prompt): @FOR /f "tokens=*" %i IN ('minikube docker-env') DO @%i

Build Docker Image : 
docker build -t node-k8s-app:latest .

Deploy to Kubernetes :
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

Check Deployment Status :
kubectl get svc

Access the Application :
minikube service node-app-service --url

📸 Screenshot
Browser output showing Minikube URL and app response:
![Browser Output](node-k8s-app-browser.png)


✨ Author
Nikhil B
DevOps Enthusiast






