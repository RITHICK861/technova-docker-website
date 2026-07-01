# TechNova Docker Website

A simple static company landing page built with HTML and CSS and containerized using Docker and Nginx.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx

## Project Structure

```
technova-docker-website/
│── index.html
│── style.css
│── Dockerfile
│── .dockerignore
```

## Build Docker Image

```bash
docker build -t technova-website .
```

## Run Docker Container

```bash
docker run -d --name technova -p 8084:80 technova-website
```

## Access Website

```
http://localhost:8084
```

## Author

Rithick KM