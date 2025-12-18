<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=2196F3&background=FFFFFF00&center=true&vCenter=true&width=435&lines=HTML+%2B+Docker;Static+Site+In+A+Box;Simple.+Lightweight.+Fast." alt="Typing SVG" />

<p align="center">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

</div>

---

## 🚀 Overview

A minimal, high-performance starter definition for serving static websites using **Nginx** inside a **Docker** container. Perfect for deployments, testing, or learning containerization basics.

## ✨ Features

- 📦 **Containerized**: Bundled with the lightweight `nginx:alpine` image.
- ⚡ **Fast**: Optimized for serving static assets.
- 🛠 **Ready-to-Deploy**: Includes `docker-compose` for orchestration.
- 📊 **Status Checks**: Built-in visual deployment status indicator.

## 🛠️ Installation & Usage

### Option 1: Docker Compose (Recommended)

The easiest way to get started.

```bash
docker-compose up --build
```

### Option 2: Docker CLI

Manual build and run commands.

```bash
# 1. Build the image
docker build -t html-docker .

# 2. Run the container
docker run --rm -p 8080:80 html-docker
```

## 🌐 Access

Open your browser and visit:

> **[http://localhost:8080](http://localhost:8080)**

## 📂 Project Structure

```bash
html-docker/
├── Dockerfile          # Image configuration
├── docker-compose.yml  # Orchestration
├── index.html          # Entry point
├── style.css           # Styling
└── README.md           # Documentation
```

---

<div align="center">
    <sub>Built with ❤️ by Naman</sub>
</div>
