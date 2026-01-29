## using docker and nginx for depoying application with LoadBanlancer

# Docker Nginx Load Balancer
This project sets up an Nginx load balancer to distribute traffic across three Python backend services running on different ports (5000, 5001, and 5002).
## 🚀 Getting Started

### 1. Install Dependencies
Run these commands to install Docker and Git on your system:

```bash
sudo dnf install -y git docker
sudo systemctl start docker
sudo systemctl enable docker
```
## 🛠 Deployment Steps

| Step | Action | Command |
| :--- | :--- | :--- |
| **1** | **Setup Environment** | `sh Dockercompose.sh` |
| **2** | **Create Nginx Config** | `vi nginx.conf` |
| **3** | **Create Dockerfile** | `vi Dockerfile` |
| **4** | **Create Orchestration** | `vi docker-compose.yaml` |
| **5** | **Launch Stack** | `docker-compose up --build -d` |
| **6** | **Verify Services** | `docker-compose ps` |

## output 
 # URL: 
    http://YOUR_EC2_PUBLIC_IP:80
