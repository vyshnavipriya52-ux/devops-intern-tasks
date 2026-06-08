#  Static Website Deployment Using Docker on EC2

## Objective

The objective of this task is to deploy a static website using Docker and Nginx on an AWS EC2 instance. This task demonstrates containerization, image creation, container deployment, and a basic GitHub integration workflow commonly used in DevOps environments.

---

## Concepts Covered

* Docker Installation and Configuration
* Docker Image Creation
* Docker Container Deployment
* Nginx Web Server
* Static Website Hosting
* GitHub Integration Workflow
* Basic CI/CD Concepts

---

## Project Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
AWS EC2 Instance
    |
    v
Docker Engine
    |
    v
Nginx Container
    |
    v
Static Website
    |
    v
End User (Browser)
```

### Architecture Explanation

* **Developer** creates and updates website files.
* **GitHub Repository** stores source code and tracks changes.
* **EC2 Instance** hosts Docker and runs containers.
* **Docker** packages the website into a portable container.
* **Nginx Container** serves the static website.
* **End User** accesses the website through a browser.

---

## Step 1: Launch AWS EC2 Instance

Created an Amazon Linux EC2 instance and configured the required security groups.

### Ports Opened

| Port | Purpose     |
| ---- | ----------- |
| 22   | SSH Access  |
| 80   | HTTP Access |

### Why?

The EC2 instance acts as the server where Docker and the website container will run.

### Outcome

A Linux server was successfully provisioned for deployment.

---

## Step 2: Connect to EC2 Instance

```bash
ssh -i key.pem ec2-user@EC2-PUBLIC-IP
```

### Why?

Allows remote access to manage the server and perform Docker deployment activities.

### Outcome

Successfully connected to the EC2 instance.

---

## Step 3: Install Docker

```bash
sudo yum update -y
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
```

Verify Installation:

```bash
docker --version
```

### Why?

Docker is required to package and run applications in isolated containers.

### Outcome

Docker was successfully installed and configured.

---

## Step 4: Create Project Structure

```text
docker-project/
│
├── Dockerfile
│
└── static-website/
    └── index.html
```

### Why?

Organizing project files makes deployment and maintenance easier.

### Outcome

Project directory structure was created.

---

## Step 5: Create Static Website

Created an HTML page:

```html
<h1>Welcome to My Docker Website</h1>
```

### Why?

This acts as the content that will be served through the Nginx container.

### Outcome

Static website files were prepared.

---

## Step 6: Create Dockerfile

Created a Dockerfile:

```dockerfile
FROM nginx:latest

COPY static-website/ /usr/share/nginx/html/
```

### Why?

The Dockerfile defines how the Docker image should be built.

Explanation:

* Uses the official Nginx image.
* Copies website files into Nginx's web root directory.

### Outcome

Docker build instructions were created.

---

## Step 7: Build Docker Image

```bash
docker build -t mywebsite .
```

### Why?

Builds a custom Docker image containing the website and Nginx server.

### Outcome

Docker image named **mywebsite** was created successfully.

---

## Step 8: Deploy Docker Container

```bash
docker run -d -p 80:80 --name mycontainer mywebsite
```

### Why?

Runs the Docker image as a container and maps:

```text
EC2 Port 80 → Container Port 80
```

This allows users to access the website through a browser.

### Outcome

Nginx container started successfully.

---

## Step 9: Verify Website Access

Open browser:

```text
http://EC2-PUBLIC-IP
```

### Expected Result

The static website page should be displayed.

### Outcome

Website was successfully hosted using Docker and Nginx.

---

## Step 10: Update Website Content

After modifying website files:

```bash
docker stop mycontainer
docker rm mycontainer

docker build -t mywebsite .

docker run -d -p 80:80 --name mycontainer mywebsite
```

### Why?

Docker images are immutable. To reflect website changes, a new image must be built and a new container deployed.

### Outcome

Updated website content was successfully deployed.

---

## Step 11: GitHub Integration Workflow

```bash
git add .
git commit -m "Updated website"
git push origin main
```

### Why?

GitHub is used for version control and collaboration.

Benefits:

* Tracks changes
* Maintains history
* Enables CI/CD integration

### Outcome

Project code was successfully stored in GitHub.

---

## Basic CI/CD Workflow

```text
Code Change
     |
     v
Git Push
     |
     v
GitHub Repository
     |
     v
Deployment Trigger
     |
     v
Docker Image Rebuild
     |
     v
Container Restart
     |
     v
Updated Website
```

### Why?

This workflow reduces manual deployment effort and ensures faster updates.

---

## Learning Outcomes

* Understood Docker architecture and containerization concepts.
* Installed and configured Docker on AWS EC2.
* Created custom Docker images using Dockerfile.
* Deployed Nginx containers to host static websites.
* Learned container lifecycle management.
* Updated website content through image rebuild and container recreation.
* Integrated project workflow with GitHub.
* Understood basic CI/CD deployment concepts.
