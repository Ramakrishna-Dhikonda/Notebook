Given your goal:

> **"I need enough Docker + Kubernetes to confidently use them in projects and clear interviews. I don't want to spend months becoming an infrastructure expert."**

I'd follow the **80/20 path**. Most Java/Spring Boot interviews for 3–5 years experience don't expect you to be a Kubernetes administrator. They expect you to understand how applications are packaged, deployed, scaled, and operated.

Think of it as:

**Docker → Package application**  
**Kubernetes → Run application at scale**

---

# Phase 1: Docker Fundamentals (Most Important)

### 1. Why Docker Exists

Understand the problem first.

Learn:

- Physical Servers
    
- Virtual Machines
    
- Containers
    
- Why containers are lightweight
    

Interview question:

> Why is Docker faster than VMs?

---

### 2. Docker Architecture

Learn:

```text
Docker Client
      |
      v
Docker Daemon
      |
      +--> Images
      +--> Containers
      +--> Networks
      +--> Volumes
```

Know:

- docker CLI
    
- dockerd
    
- Docker Engine
    

Interview:

> What happens internally when you run docker run?

---

### 3. Images and Containers

Must know deeply:

- Image
    
- Layer
    
- Read-only layers
    
- Copy-on-write
    
- Container lifecycle
    

Commands:

```bash
docker images
docker ps
docker run
docker stop
docker rm
```

Interview:

> Difference between Image and Container?

---

### 4. Dockerfile

Most important Docker topic.

Learn:

```dockerfile
FROM
WORKDIR
COPY
RUN
EXPOSE
ENV
CMD
ENTRYPOINT
```

Build:

```bash
docker build
```

Run:

```bash
docker run
```

Interview:

> Difference between CMD and ENTRYPOINT?

---

### 5. Image Optimization

Learn:

- Layer caching
    
- Multi-stage builds
    
- Smaller images
    

Example:

```dockerfile
FROM maven AS builder
...
FROM eclipse-temurin
...
```

Interview:

> Why use multi-stage builds?

---

### 6. Networking

Learn:

```text
Container -> Container
Host -> Container
```

Know:

- Bridge network
    
- Host network
    
- Port mapping
    

Commands:

```bash
docker network ls
docker network inspect
```

Interview:

> How do two containers communicate?

---

### 7. Volumes

Learn:

```text
Container storage is temporary
Volume storage is persistent
```

Commands:

```bash
docker volume create
```

Interview:

> Why are volumes needed?

---

### 8. Docker Compose

Very important for real projects.

Run:

```text
Spring Boot
PostgreSQL
Redis
Kafka
```

together.

Learn:

```yaml
services:
```

Interview:

> Why use Docker Compose?

---

# Phase 2: Spring Boot + Docker

This is where interviews become practical.

Learn to:

### Containerize a Spring Boot app

```bash
mvn clean package

docker build

docker run
```

### Pass Environment Variables

```bash
docker run \
-e DB_HOST=...
```

### Connect Spring Boot + PostgreSQL

via Docker Compose.

If you can do this comfortably, you're already ahead of many developers.

---

# Phase 3: Kubernetes Fundamentals

Now switch mindset.

Docker = One container.

Kubernetes = Managing thousands of containers.

---

### 1. Why Kubernetes Exists

Problem:

```text
100 containers
200 containers
500 containers
```

Questions arise:

- How to scale?
    
- How to restart failed containers?
    
- How to load balance?
    
- How to update without downtime?
    

Kubernetes solves these.

Interview:

> Why not just use Docker alone?

---

### 2. Kubernetes Architecture

Understand at a high level.

```text
Master / Control Plane

API Server
Scheduler
Controller Manager
etcd

Worker Node

Kubelet
Container Runtime
Pods
```

Don't go too deep initially.

Just know responsibilities.

---

### 3. Pods

Most important Kubernetes concept.

Understand:

```text
Container
   ↓
Pod
```

A Pod can contain:

```text
1 container
or
multiple containers
```

Interview:

> Why does Kubernetes use Pods instead of Containers?

---

### 4. Deployments

Learn:

```yaml
kind: Deployment
```

Responsibilities:

- Create pods
    
- Maintain desired count
    
- Rolling updates
    

Interview:

> What happens if a pod crashes?

---

### 5. ReplicaSets

Learn relationship:

```text
Deployment
      |
      v
ReplicaSet
      |
      v
Pods
```

Interview:

> Difference between Deployment and ReplicaSet?

---

### 6. Services

Pods are ephemeral.

Need stable access.

Learn:

```yaml
ClusterIP
NodePort
LoadBalancer
```

Interview:

> How do clients access Pods?

---

### 7. ConfigMaps

Store:

```text
application properties
```

Interview:

> Why not hardcode configs?

---

### 8. Secrets

Store:

```text
passwords
tokens
keys
```

Interview:

> Difference between ConfigMap and Secret?

---

### 9. Ingress

Learn conceptually.

```text
Internet
    |
Ingress
    |
Services
    |
Pods
```

Interview:

> How can multiple applications share one load balancer?

---

### 10. Rolling Updates

Very common interview topic.

Understand:

```text
Version 1
    ->
Version 2
```

without downtime.

Commands:

```bash
kubectl rollout
```

Interview:

> How does Kubernetes achieve zero-downtime deployment?

---

### 11. Health Checks

Learn:

```yaml
livenessProbe
readinessProbe
```

Interview:

> Difference between readiness and liveness probe?

This gets asked a lot.

---

# Phase 4: Spring Boot + Kubernetes

Deploy a real application.

Learn:

### Deployment

```yaml
deployment.yaml
```

### Service

```yaml
service.yaml
```

### ConfigMap

```yaml
configmap.yaml
```

### Secret

```yaml
secret.yaml
```

Deploy:

```bash
kubectl apply -f .
```

This is enough for many interviews.

---

# Phase 5: Interview-Only Topics

Know these conceptually:

### Horizontal Scaling

```text
3 Pods
→
10 Pods
```

### Auto Scaling

```text
HPA
```

### Resource Limits

```yaml
requests:
limits:
```

### StatefulSet

Know when it's used:

```text
Databases
Kafka
ZooKeeper
```

### DaemonSet

One pod per node.

Examples:

```text
Monitoring agents
Logging agents
```

---

# Final Learning Order

```text
1. Containers vs VMs
2. Docker Architecture
3. Images
4. Layers
5. Containers
6. Dockerfile
7. Networking
8. Volumes
9. Docker Compose
10. Spring Boot + Docker

11. Why Kubernetes
12. Kubernetes Architecture
13. Pods
14. Deployments
15. ReplicaSets
16. Services
17. ConfigMaps
18. Secrets
19. Ingress
20. Health Checks
21. Rolling Updates
22. Spring Boot + Kubernetes

23. HPA
24. StatefulSet
25. DaemonSet
26. Resource Limits
```

If you complete everything up to **Spring Boot + Kubernetes**, you'll be in a strong position for most Java backend interviews in the **3–6 year experience range**. The last four topics are what typically separate a "used Kubernetes" candidate from someone who only followed a tutorial.