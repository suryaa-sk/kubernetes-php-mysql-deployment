# Kubernetes Application Deployment – PHP, MySQL & WordPress

## Project Overview

This project focuses on deploying a multi-tier application using Kubernetes. It demonstrates Kubernetes container orchestration, service configuration, persistent storage management, authentication, and secure application configuration.

The project involves deploying MySQL and WordPress using Kubernetes resources while configuring NFS-based storage for persistent data management.

## Project Objectives

- Deploy applications using Kubernetes Pods and Deployments.
- Create and verify Kubernetes Services.
- Generate an authentication token and access the Kubernetes Dashboard.
- Configure an NFS server for MySQL and WordPress deployment.
- Configure the NFS client.
- Create and verify Persistent Volumes (PV).
- Create Kubernetes Secrets to store sensitive MySQL deployment information.
- Create ConfigMaps to store non-sensitive WordPress configuration information.

## Technologies Used

- Kubernetes
- Docker
- MySQL
- WordPress
- PHP
- NFS (Network File System)
- Persistent Volumes (PV)
- Persistent Volume Claims (PVC)
- Kubernetes Dashboard
- Secrets
- ConfigMaps
- YAML

## Project Implementation

### 1. Pods, Services and Deployments
Getting started with Kubernetes Pods, Services, and Deployments to manage application workloads.

### 2. Create and Verify Services
Creating Kubernetes Services and verifying application connectivity.

### 3. Kubernetes Dashboard Authentication
Generating an authentication token and accessing the Kubernetes Dashboard.

### 4. NFS Server Configuration
Configuring an NFS server to provide shared storage for MySQL and WordPress deployments.

### 5. NFS Client Configuration
Setting up the NFS client to connect to the configured NFS server.

### 6. Persistent Volume Configuration
Creating and verifying Persistent Volumes to provide persistent storage for application data.

### 7. Kubernetes Secrets
Creating Kubernetes Secrets to securely store sensitive information required for MySQL deployment.

### 8. Kubernetes ConfigMaps
Creating ConfigMaps to manage non-sensitive configuration information for WordPress deployment.

## Expected Outcome

The project demonstrates how Kubernetes can be used to deploy and manage a multi-tier application with persistent storage, service connectivity, dashboard access, and configuration management.

## Repository Structure

```text
kubernetes-php-mysql-deployment/
│
├── README.md
│
├── deployments/
│   ├── mysql-deployment.yaml
│   └── wordpress-deployment.yaml
│
├── services/
│   ├── mysql-service.yaml
│   └── wordpress-service.yaml
│
├── storage/
│   ├── nfs-pv.yaml
│   └── nfs-pvc.yaml
│
├── configuration/
│   ├── mysql-secret.yaml
│   └── wordpress-configmap.yaml
│
└── dashboard/
    └── dashboard-access.yaml
```

*Note: This is the planned repository structure. Files will be added and updated during implementation.*

## Project Status

In Progress – Repository preparation and project implementation.

## Learning Outcomes

- Understanding Kubernetes architecture and resources.
- Deploying and managing containerized applications.
- Configuring Kubernetes networking and services.
- Managing persistent application data.
- Implementing Kubernetes Secrets and ConfigMaps.
- Understanding Kubernetes Dashboard authentication.
- Working with NFS-based persistent storage.

## Acknowledgement

Project based on the Kubernetes application deployment assignment provided as part of the Simplilearn DevOps and Cloud Computing program.
