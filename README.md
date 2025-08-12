## Kubernetes Cluster Setup with Minikube
This project demonstrates how to set up a local Kubernetes cluster using Minikube, deploy a simple Nginx application, expose it via a service, and perform basic operations like scaling and inspection. The goal is to understand Kubernetes basics, including deployments, services, and pod management.

### Prerequisites

- Docker: Install Docker from https://docs.docker.com/get-docker/ and ensure it's running.
- Minikube: A tool to run a single-node Kubernetes cluster locally.
- kubectl: The Kubernetes command-line tool for cluster interaction.
- A machine with at least 2 CPUs, 2GB RAM, and 20GB free disk space.
- Internet access for downloading tools and images.

### Installation
1. Install Minikube
On macOS (using Homebrew):
```
brew install minikube
```
On Linux (binary download for amd64):
```
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```
2. Install kubectl
On macOS (using Homebrew):
```
brew install kubectl
```
On Linux (binary download for amd64):
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```
Verify installations:
```
minikube version
kubectl version --client
```
3. Start the Minikube Cluster
```
minikube start --driver=docker
```
Verify the cluster is running:
```
minikube status
kubectl get nodes
```

### Deployment

1. Create a Deployment

Create a file named deployment.yaml with the following content to deploy an Nginx web server.

Apply the deployment:
```
kubectl apply -f deployment.yaml
```
2. Expose the Deployment
Create a file named service.yaml to expose the Nginx deployment as a NodePort service.

Apply the service:
```
kubectl apply -f service.yaml
```
Access the service locally:
```
minikube service nginx-service
```
### Verification
1. Check Pods and Services
Verify the pods and services are running:
```
kubectl get pods
kubectl get services
```
2. Scale the Deployment
Scale the deployment to 3 replicas:
```
kubectl scale deployment nginx-deployment --replicas=3
```
Verify scaling:
```
kubectl get pods
```
3. Inspect Logs and Details
Check pod details:
```
kubectl describe pod nginx-deployment-66b6c48dd5-dsdfg
```
View container logs:
```
kubectl logs nginx-deployment-66b6c48dd5-dsdfg
```
### Cleanup
Stop and delete the cluster when done:
```
minikube stop
minikube delete
```

