# Fleets Microservices

A Kubernetes-based fleet management system for tracking vehicle positions in real-time.

## Overview

This project deploys a microservices architecture for fleet management using Kubernetes. The system simulates vehicle positions, tracks them, and provides a web interface for monitoring.

## Architecture

The application consists of the following components:

- **Webapp** - Angular-based frontend for visualizing fleet data
- **API Gateway** - Routes requests between frontend and services
- **Position Tracker** - Processes and stores vehicle position data
- **Position Simulator** - Generates simulated vehicle position data
- **Queue** - ActiveMQ message broker for service communication
- **MongoDB** - Database for persistent storage

## Prerequisites

- Kubernetes cluster (local or cloud)
- kubectl CLI configured
- Minimum resources: 2 CPU cores, 4GB RAM

## Quick Start

Deploy all components in order:

```bash
# 1. Deploy MongoDB
kubectl apply -f mongo.yaml

# 2. Deploy application workloads
kubectl apply -f workloads.yaml

# 3. Deploy services
kubectl apply -f services.yaml
```

## Verify Deployment

Check that all pods are running:

```bash
kubectl get pods
kubectl get services
```

## Access the Application

- **Web Interface**: <http://localhost:30080>
- **Queue Management Console**: <http://localhost:30010>

## Services

| Service                    | Type      | Port          | NodePort | Purpose             |
| -------------------------- | --------- | ------------- | -------- | ------------------- |
| fleetman-webapp            | NodePort  | 80            | 30080    | Web UI              |
| fleetman-queue             | NodePort  | 8161, 61616   | 30010    | Message queue       |
| fleetman-api-gateway       | ClusterIP | 8080          | -        | API routing         |
| fleetman-position-tracker  | ClusterIP | 8080          | -        | Position processing |
| fleetman-mongodb           | ClusterIP | 27017         | -        | Database            |

## Configuration

All services use the `production-microservice` Spring profile. To modify:

1. Update environment variables in `workloads.yaml`
2. Reapply the configuration: `kubectl apply -f workloads.yaml`

## Cleanup

Remove all resources:

```bash
kubectl delete -f services.yaml
kubectl delete -f workloads.yaml
kubectl delete -f mongo.yaml
```

## Troubleshooting

**Pods not starting:**

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

**Service not accessible:**

```bash
kubectl get svc
kubectl describe svc <service-name>
```


## Technology Stack

- Kubernetes
- Spring Boot (microservices)
- Angular (frontend)
- ActiveMQ (messaging)
- MongoDB (database)

## References

- **Source Repository**: <https://github.com/DickChesterwood/k8s-fleetman>
- **Docker Images**: <https://hub.docker.com/u/richardchesterwood>
