# Dockerized Web App (NGINX)

This is my first Docker project.  
The goal was to learn how to build a Docker image and run a web application inside a container.

## What this project demonstrates
- Writing a Dockerfile
- Building Docker images
- Running containers with port mapping
- Serving a static web page using NGINX

## Technologies used
- Docker
- NGINX
- HTML

## How to run the project

```bash
docker build -t my-web-app .
docker run -d -p 8080:80 my-web-app
