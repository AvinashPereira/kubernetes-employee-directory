# Kubernetes Employee Directory Application

## Project Overview

This project demonstrates deploying a containerized Employee Directory web application on Kubernetes using Minikube.

The application was originally containerized using Docker and then deployed to Kubernetes using Deployment, Service, Namespace and ConfigMap resources.

## Technologies Used

* Kubernetes
* Minikube
* Docker
* YAML
* NGINX

## Architecture

Docker Image → Kubernetes Deployment → Pods → Kubernetes Service → Browser Access

## Kubernetes Resources

### Namespace

Created a dedicated namespace to isolate application resources.

### Deployment

Managed multiple pod replicas and application lifecycle.

### Service

Exposed the application using a NodePort service.

### ConfigMap

Stored application configuration separately from container images.

## Project Files

* namespace.yaml
* deployment.yaml
* service.yaml
* configmap.yaml

## Deployment Steps

Create Namespace:

kubectl apply -f namespace.yaml

Deploy Application:

kubectl apply -f deployment.yaml

Create Service:

kubectl apply -f service.yaml

Verify Pods:

kubectl get pods -n employee-directory

Verify Service:

kubectl get svc -n employee-directory

Access Application:

minikube service employee-directory-service -n employee-directory

## Skills Demonstrated

* Kubernetes Deployments
* Pod Management
* Namespaces
* Services
* ConfigMaps
* Container Orchestration
* Docker Integration
* Minikube Administration

## Outcome

Successfully deployed a Dockerized Employee Directory application on Kubernetes with high availability using multiple pod replicas and service-based access.
