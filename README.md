# 🚀 Task 06 — Jenkins CI/CD Pipeline for HTML + CSS Website

## 🧩 Project Overview
This task demonstrates how to configure a **Jenkins Declarative Pipeline** to automate the complete CI/CD workflow for a static **HTML + CSS website** using **Docker** and **AWS EC2**.  
The entire process — from code pull to deployment — runs on a **single EC2 instance**.

---

## ⚙️ Objective
Create a Jenkins pipeline that:
1. Pulls source code from **GitHub**
2. Builds a **Docker image** of the website
3. Pushes the image to **Docker Hub** (`instantprachi` namespace)
4. Deploys the latest container on the same EC2 instance

---

## 🖥️ Tech Stack
- **Jenkins** – Continuous Integration/Deployment
- **Docker** – Containerization
- **AWS EC2 (Ubuntu)** – Server environment
- **Nginx** – Static web server for HTML/CSS site
- **Git & GitHub** – Source code management

---

## 🧱 Directory Structure

```bash
html-css-website/
│
├── index.html
├── style.css
├── images/
├── Dockerfile
└── Jenkinsfile
```

---

## 🐳 Dockerfile

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
This Dockerfile copies the website files into an Nginx container and serves them on port 80.

### 🧾 Jenkinsfile
```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-login')
        IMAGE_NAME = "amanrajraw0/instantprachi"
    }

    stages {
        stage('Pull from GitHub') {
            steps {
                git branch: 'main', url: 'https://github.com/Amanrajraw0/website_for_task06.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Login to Docker Hub') {
            steps {
                sh "echo ${DOCKERHUB_CREDENTIALS_PSW} | docker login -u ${DOCKERHUB_CREDENTIALS_USR} --password-stdin"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh "docker push ${IMAGE_NAME}:latest"
            }
        }

        stage('Deploy on EC2') {
            steps {
                sh '''
                docker rm -f htmlcss_container || true
                docker run -d -p 80:80 --name htmlcss_container ${IMAGE_NAME}:latest
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Build, Push, and Deployment Successful!'
        }
        failure {
            echo '❌ Pipeline Failed!'
        }
    }
}
```

## 🔑 Jenkins Configuration Steps
1. Install required tools on EC2
```bash
sudo apt update -y
sudo apt install git docker.io openjdk-17-jdk -y
sudo systemctl enable docker
sudo systemctl start docker
```
2. Install Jenkins
```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update -y
sudo apt install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins
```
3. Grant Docker access to Jenkins
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```
### 4. Add Docker Hub Credentials
- Go to **Jenkins → Manage Jenkins → Credentials → System → Global Credentials**
- Add new credential:
  - **Username:** Docker Hub username  
  - **Password:** Docker Hub password  
  - **ID:** `dockerhub-login`

---

### 5. Create Pipeline Job
- Go to **Jenkins Dashboard → New Item → Pipeline**
- **Name:** `HTML-CSS-Pipeline`
- Choose **Pipeline from SCM**
- **SCM:** Git  
- **Repository URL:** your GitHub repo URL  
- **Save** and click **Build Now**
### 🌐 Deployment

Once the pipeline runs successfully, your site will be live at:

```bash
http://13.60.37.68
```
### 📦 Docker Hub Output
```bash
amanrajraw0/instantprachi:latest
```
### 🧠 Learning Outcomes
- Understood **Declarative Jenkins Pipelines**
- Learned to integrate **Jenkins + Docker + GitHub**
- Automated **build, push, and deploy** processes
- Hosted a **static HTML + CSS website** on **AWS EC2** using Docker

---

### 🏁 Final Result
A fully automated **CI/CD pipeline** that:
- Detects code updates on **GitHub**
- Builds **Docker images**
- Pushes them to **Docker Hub**
- Deploys automatically on the same **EC2 instance**





