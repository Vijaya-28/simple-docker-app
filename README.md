# Simple Docker App with Jenkins CI/CD

This is a basic **Flask web application** containerized using Docker and automated using a **Jenkins Pipeline**.  
The pipeline handles building the Docker image, running basic tests, pushing to DockerHub, and deploying the app.

---

## 🚀 Tech Stack

- Python (Flask)
- Docker
- Jenkins
- GitHub
- CI/CD Pipeline

---

## 📁 Project Structure

simple-docker-app/
├── app.py # Flask web app
├── Dockerfile # Builds Docker image
├── requirements.txt # Python dependencies
├── Jenkinsfile # Jenkins pipeline definition
└── README.md

yaml
Copy
Edit

---

## 🔧 Jenkins Pipeline Stages

The Jenkins pipeline performs:

1. **Checkout** – Pulls latest code from GitHub
2. **Build** – Builds Docker image using `Dockerfile`
3. **Test** – Runs a simple health check using `curl`
4. **Push to DockerHub** – Tags and pushes image to your DockerHub repo
5. **Deploy** – Runs the container

---

## ⚙️ Setup Instructions

### 🔹 1. Clone this repo

```bash
git clone https://github.com/<your-username>/simple-docker-app.git
cd simple-docker-app
