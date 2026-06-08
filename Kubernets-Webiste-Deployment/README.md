#  Kubernetes Website Deployment on AWS EC2

## Objective

The objective of this task is to deploy a website on a Kubernetes cluster running on an AWS EC2 instance. This task demonstrates Kubernetes cluster initialization, networking configuration, application deployment, deployment scaling, and service exposure using NodePort.

---

## Concepts Covered

* Kubernetes Cluster Initialization
* Flannel Network Configuration
* NGINX Deployment
* Deployment Scaling
* Service Exposure using NodePort

---

## Architecture

```text
AWS EC2 Instance
        |
        v
 Kubernetes Cluster
        |
        v
 NGINX Deployment
        |
        v
 Kubernetes Service
   (NodePort)
        |
        v
     Browser
```

### Architecture Explanation

* EC2 acts as the server where Kubernetes is installed.
* Kubernetes manages containerized applications.
* NGINX is deployed as a containerized application.
* Service exposes the application outside the cluster using NodePort.
* Users access the application through a web browser.

---

## Step 1: Launch EC2 Instance

Created an Amazon EC2 instance using AWS.

### Steps Performed

* Logged into AWS Management Console.
* Launched an Amazon Linux EC2 instance.
* Allowed required security group ports:

  * SSH – 22
  * HTTP – 80
  * NodePort Range – 30000–32767

### Purpose

EC2 acts as the server where the Kubernetes cluster runs.

### Outcome

A server was provisioned successfully for Kubernetes installation.

---

## Step 2: Connect to EC2 Instance

Connected to the server using SSH.

```bash
ssh -i key.pem ec2-user@EC2-PUBLIC-IP
```

### Purpose

Allows remote access to configure and manage the server.

### Outcome

Successfully connected to the EC2 instance.

---

## Step 3: Update the Server

Updated system packages.

```bash
sudo yum update -y
```

### Purpose

* Updates existing packages.
* Improves system security.
* Prevents dependency issues during installation.

### Outcome

System packages were updated successfully.

---

## Step 4: Install Docker

Installed Docker container runtime.

```bash
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
```

### Purpose

Docker is required because Kubernetes runs applications inside containers.

### Outcome

Docker was installed and configured successfully.

---

## Step 5: Install Kubernetes Tools

Installed Kubernetes components:

* kubeadm
* kubelet
* kubectl

### Purpose of Components

| Tool    | Purpose                                |
| ------- | -------------------------------------- |
| kubeadm | Initializes Kubernetes Cluster         |
| kubelet | Runs containers on the node            |
| kubectl | Command-line tool to manage Kubernetes |

### Outcome

Kubernetes tools were installed successfully.

---

## Step 6: Initialize Kubernetes Cluster

Initialized the cluster using:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

### Purpose

* Creates the Kubernetes control plane.
* Generates cluster configuration files.
* Starts core Kubernetes components.

### Outcome

Kubernetes cluster was initialized successfully.

---

## Step 7: Configure kubectl Access

Configured kubectl for the current user.

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Purpose

Allows cluster management without requiring root privileges.

### Outcome

kubectl access was configured successfully.

---

## Step 8: Install Pod Network

Installed Flannel network plugin.

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### Purpose

Provides networking between pods running inside the Kubernetes cluster.

### Outcome

Flannel networking was configured successfully.

---

## Step 9: Verify Cluster Status

Verified node and pod status.

```bash
kubectl get nodes
kubectl get pods -A
```

### Purpose

To confirm:

* Node status is Ready.
* System pods are running correctly.

### Outcome

Cluster health was verified successfully.

---

## Step 10: Deploy NGINX Application

Created an NGINX deployment.

```bash
kubectl create deployment nginx --image=nginx
```

### Purpose

Deployments create and manage pods running containerized applications.

### Outcome

NGINX deployment was created successfully.

---

## Step 11: Scale the Deployment

Scaled the deployment to three replicas.

```bash
kubectl scale deployment nginx --replicas=3
```

### Purpose

Scaling creates multiple pods to handle increased traffic and improve availability.

Example:

```text
Pod 1
Pod 2
Pod 3
```

### Outcome

Three NGINX pods were created successfully.

---

## Step 12: Expose the Application

Created a NodePort service.

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

### Purpose

Exposes the application outside the Kubernetes cluster.

Example Output:

```text
80:32028
```

Meaning:

```text
EC2-PUBLIC-IP:32028
```

### Outcome

Application became accessible externally.

---

## Step 13: Access Application in Browser

Opened:

```text
http://EC2-PUBLIC-IP:32028
```

### Result

The default NGINX webpage appeared successfully.

### Outcome

The Kubernetes deployment was verified successfully.

---

## Learning Outcomes

* Understood Kubernetes architecture and core components.
* Installed Docker and Kubernetes tools on AWS EC2.
* Initialized a Kubernetes cluster using kubeadm.
* Configured Flannel networking for pod communication.
* Deployed NGINX applications using Kubernetes Deployments.
* Scaled deployments using replicas.
* Exposed applications using NodePort services.
* Verified application accessibility through a browser.
