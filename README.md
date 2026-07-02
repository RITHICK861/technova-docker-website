# Dockerized Static Company Website

A simple static company landing page developed using HTML5 and CSS3, containerized with Docker, and served using the Nginx web server. This project demonstrates the fundamentals of Docker containerization and static website deployment.

## Features

- Responsive company landing page
- Navigation bar with multiple sections
- Hero section with call-to-action
- About and Services sections
- Dockerized using Nginx
- Easy local deployment using Docker

## Tech Stack

- HTML5
- CSS3
- Docker
- Nginx
- Git
- GitHub
- VS Code

## Project Structure

```
technova-docker-website/
│── index.html
│── style.css
│── Dockerfile
│── .dockerignore
└── README.md
```

## Prerequisites

- Docker Desktop
- Git
- VS Code

## Build the Docker Image

```bash
docker build -t technova-website .
```

## Run the Docker Container

```bash
docker run -d --name technova -p 8084:80 technova-website
```

## View the Website

Open your browser and visit:

```
http://localhost:8084
```

## Docker Commands

```bash
docker ps
docker images
docker logs technova
docker stop technova
docker start technova
docker rm -f technova
```

## Learning Outcomes

- Created a static website using HTML and CSS.
- Learned how to write a Dockerfile.
- Built a Docker image using Docker CLI.
- Deployed the website inside an Nginx container.
- Managed containers and images using Docker commands.
- Used Git and GitHub for version control and project hosting.

## Future Enhancements

- Add JavaScript for interactive features.
- Make the website fully responsive for all devices.
- Automate Docker image builds using Jenkins.
- Push Docker images to Docker Hub.
- Deploy the application on a cloud platform such as AWS.

## Author

**Rithick KM**