# 🚀 Dockerized Full-Stack Web Application (Node.js + PostgreSQL)

A production-ready, containerized full-stack application built with **Node.js (Express API)** and **PostgreSQL**, fully orchestrated using **Docker Compose** and deployed live on an **AWS EC2** instance.

---

## 🏗️ Architecture & Features

- **Backend API**: Node.js & Express serving containerized health check and database query endpoints.
- **Database**: PostgreSQL 15 running in an isolated Docker container with persistent data storage.
- **Orchestration**: Single-command execution using Docker Compose for seamless multi-container networking.
- **Cloud Infrastructure**: Hosted on an AWS EC2 instance with custom Security Group configurations.

---

## 🛠️ Tech Stack

- **OS / Environment**: Linux (Amazon Linux 2023 / Ubuntu)
- **Containerization**: Docker, Docker Compose
- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Cloud Platform**: AWS EC2

---

## 📁 Repository Structure

```text
.
├── Dockerfile              # Docker instructions for the Node.js API
├── docker-compose.yml      # Orchestration file for API & PostgreSQL services
├── package.json            # Node.js dependencies and scripts
├── server.js               # Express application logic with PostgreSQL pool connection
└── README.md               # Project documentation
```

## ⚡ Quick Start (Local or Cloud Server)

### Prerequisites

Make sure you have Docker and Docker Compose installed on your system:

```bash
docker --version
docker compose version

```

### Steps to Run

1. **Clone the Repository**
```bash
git clone https://github.com/hussaindenish/dockerized-fullstack-app.git

```


2. **Spin Up the Containers**
Run the following command to build the Node.js image and start both services in detached mode:
```bash
docker compose up --build -d

```


3. **Verify Running Containers**
```bash
docker ps

```


4. **Access the Application**
Open your browser and navigate to:
* **Local**: `http://localhost:3000`
* **Remote/EC2**: `http://<YOUR_EC2_PUBLIC_IP>:3000`



---

## 🔍 Key DevOps Concepts Implemented

* **Service Networking**: Configured an isolated bridge network allowing Node.js to communicate with PostgreSQL using internal service hostnames (`db`).
* **Data Persistence**: Utilized Docker named volumes (`postgres_data`) to protect database records across container restarts.
* **Environment Parity**: Eliminated "works on my machine" issues by guaranteeing identical runtime environments locally and on AWS EC2.

---

## 📩 Contact & Connect

* **LinkedIn**: [Danish Hussain](https://www.linkedin.com/in/hussaindenish/)
* **GitHub**: [@hussaindenish](https://github.com/hussaindenish/)
