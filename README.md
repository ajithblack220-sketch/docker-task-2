# docker-task-2
Personal Portfolio Website using Docker, Docker Compose and AWS EC2.
# Docker Task 2 – Build and Run a Website Using Docker

## Project Overview
This project demonstrates how to create and run a simple website using Docker and Docker Compose on an AWS EC2 instance.

The website is built using HTML and deployed inside a Docker container.

## Technologies Used
- AWS EC2
- Docker
- Docker Compose
- HTML
- Linux (Amazon Linux)
- Git & GitHub

## Project Structure

```text
docker-task-2/
├── Dockerfile
├── docker-compose.yml
├── index.html
└── README.md
```

## Implementation Steps

1. Launched an AWS EC2 Linux instance.
2. Connected to the EC2 instance using SSH.
3. Installed and configured Docker.
4. Created a Dockerfile to build the website image.
5. Created a Docker Compose file to manage the container.
6. Built and started the website using Docker Compose.
7. Accessed the website through the EC2 public IP address.
8. Uploaded the project files to GitHub.

## Docker Commands Used

```bash
docker --version
docker images
docker ps
docker ps -a
docker build -t my-website .
docker compose up -d
docker compose down
docker logs <container_id>
```

## Expected Output

A simple website running successfully inside a Docker container and accessible through a web browser using the EC2 public IP address.

## Learning Outcomes

- Understanding Docker fundamentals.
- Creating and building Docker images.
- Running and managing Docker containers.
- Using Docker Compose.
- Deploying a website on AWS EC2.
- Managing project files using Git and GitHub.

## Author
Ajith Kumar

## Project Status
Completed
