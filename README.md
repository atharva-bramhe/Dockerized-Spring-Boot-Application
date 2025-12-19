
## 📌 Project Overview

This project demonstrates how to **containerize a Java Spring Boot application using Docker**, run it as a container, manage containers and networks, use **Docker Compose**, and finally **push the Docker image to Docker Hub**.

The project is suitable for beginners and is **resume-ready**.

---

## 🛠️ Tech Stack

* Java (Spring Boot)
* Docker
* Docker Compose
* Docker Hub
* Linux (EC2 / VM)

---

## 📁 Project Structure

```
docker-springboot-app/
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── README.md
└── src/
```

---

## 🚀 Step-by-Step Implementation

### 1️⃣ Clone the GitHub Repository

```bash
git clone https://github.com/atulkamble/docker-springboot-app.git
cd docker-springboot-app
```

---

### 2️⃣ Build Docker Image

Build the Docker image using the Dockerfile:

```bash
sudo docker build -t atharvabramhe/docker-springboot-app:latest .
```

Verify the image:

```bash
sudo docker images
```

---

### 3️⃣ Run the Container

Run the Spring Boot application as a container:

```bash
sudo docker run -d -p 8080:8080 atharvabramhe/docker-springboot-app
```

Check running containers:

```bash
sudo docker container ls
```

---

### 4️⃣ Stop the Running Container

```bash
sudo docker container stop <container_id>
```

---

### 5️⃣ Run Application Using Docker Compose

Start services using Docker Compose:

```bash
sudo docker compose up -d
```

Verify containers:

```bash
sudo docker container ls
```

---

### 6️⃣ Docker Network Management

List existing networks:

```bash
sudo docker network ls
```

Create a custom network:

```bash
sudo docker network create mynetwork
```

Verify network creation:

```bash
sudo docker network ls
```

---

### 7️⃣ Update Docker Compose Configuration

Edit the `docker-compose.yml` file if needed:

```bash
sudo nano docker-compose.yml
```

Apply changes:

```bash
sudo docker compose up -d
```

---

### 8️⃣ Login to Docker Hub

Authenticate with Docker Hub:

```bash
docker login
```

---

### 9️⃣ Push Docker Image to Docker Hub

Push the Docker image to Docker Hub:

```bash
sudo docker push atharvabramhe/docker-springboot-app:latest
```

✅ Note: Docker images can be pushed **even if containers are stopped**.

---

## 🔍 Verify on Docker Hub

1. Login to [https://hub.docker.com](https://hub.docker.com)
2. Go to **Repositories**
3. Confirm `docker-springboot-app` is visible

---

## ▶️ Pull & Run Image from Docker Hub

```bash
docker pull atharvabramhe/docker-springboot-app:latest
docker run -p 8080:8080 atharvabramhe/docker-springboot-app:latest
```

---

## 🧠 Key Learnings

* Difference between Docker **images** and **containers**
* Building and running containers
* Docker networking
* Docker Compose orchestration
* Pushing images to Docker Hub

---



Just tell me 🚀
