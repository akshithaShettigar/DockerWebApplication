# Docker Web App

## Project Description
Docker Web App is a simple web application developed using Python Flask and deployed using Docker containers.

## Technologies Used
- Python
- Flask
- Docker
- Ubuntu Linux
- Git
- GitHub

## Project Structure
```text
Docker Web App/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── .gitignore
```

## Installation and Execution

### 1. Build Docker Image
```bash
sudo docker build -t docker-web-app .
```

### 2. Run Docker Container
```bash
sudo docker run -d -p 5000:5000 --name my-web-container docker-web-app
```

### 3. Access Application

Open your browser:

http://localhost:5000

## Expected Output
Welcome to My Docker Web App!

## Project Outcome
Successfully developed and deployed a Flask web application inside a Docker container.
