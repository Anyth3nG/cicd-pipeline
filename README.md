# CI/CD Pipeline with GitHub Actions & Docker

A simple Flask web application with a fully automated CI/CD pipeline that builds and publishes a Docker image to Docker Hub on every push to main.

## Architecture
Code Push → GitHub Actions → Docker Build → Docker Hub  

## Tech Stack

- **Python / Flask** — web application
- **Docker** — containerization
- **GitHub Actions** — CI/CD automation
- **Docker Hub** — container registry

## How It Works

1. Code is pushed to the main branch
2. GitHub Actions automatically triggers the workflow
3. The workflow builds a Docker image from the Dockerfile
4. The image is pushed to Docker Hub tagged as latest

## Project Structure
cicd-pipeline/  
├── app/  
│   ├── app.py  
│   └── requirements.txt  
├── .github/  
│   └── workflows/  
│       └── deploy.yml  
├── Dockerfile  
└── README.md  
 
## Running Locally

Build and run the container:

```bash
docker build -t cicd-pipeline .
docker run -p 5000:5000 cicd-pipeline
```

Visit `http://localhost:5000`

## Pipeline Setup

To use this pipeline you need two GitHub repository secrets:

| Secret | Description |
|--------|-------------|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Your Docker Hub access token |
