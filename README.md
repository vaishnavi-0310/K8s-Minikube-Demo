# Kubernetes Cluster Locally with Minikube


## Objective
Deploy and manage apps in Kubernetes.


## Tools
- Minikube
- Kubectl
- Docker


## Basic steps (PowerShell / Windows Terminal)

1. Start Minikube (using Docker driver): 
   ```bash
   minikube start --driver=docker
   minikube status
   docker ps
   minikube dashboard


2. Apply manifests: 
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml


3. Check pods and services: 
   ```bash
   kubectl get pods
   kubectl get svc

4. Open the service in your browser:
   ```bash
   minikube service hello-minikube --url
   

5. Scale deployment to 4 or 2 replicas:
   ```bash
   kubectl scale deployment hello-minikube --replicas=4
   kubectl scale deployment hello-minikube --replicas=2


6. See pod details and logs: 
   ```bash
   kubectl get pods -l app=hello-minikube
   kubectl describe pod <pod-name>
   kubectl logs <pod-name>


7. Cleanup:  
   ```bash
   kubectl delete -f service.yaml
   kubectl delete -f deployment.yaml
   minikube delete

