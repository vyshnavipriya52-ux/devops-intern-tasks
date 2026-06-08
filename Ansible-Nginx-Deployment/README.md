#  Nginx Deployment Using Ansible

## Objective

The objective of this task is to automate the installation and configuration of the Nginx web server on a remote Linux server using Ansible. This reduces manual effort, ensures consistency across servers, and demonstrates infrastructure automation practices.

---

## Concepts Covered

* Ansible Architecture
* Control Node and Managed Node
* SSH Key-Based Authentication
* Inventory Configuration
* Playbook Creation
* Nginx Deployment Automation

---

## Architecture

```text
Ansible Controller
        |
        | SSH Connection
        v
   Managed Node
    (Web Server)
        |
        v
      Nginx
```

### Architecture Explanation

* **Controller Node**: The machine where Ansible is installed and from which automation tasks are executed.
* **Managed Node**: The target server on which configurations and software installations are performed.
* **SSH**: Used by Ansible to securely connect to managed nodes without requiring any agent installation.

---

## Step 1: Create EC2 Instances

Created two AWS EC2 instances:

* ansible-controller
* web-server

### Why?

Ansible follows a controller-managed node architecture. One server is required to run Ansible, while another server acts as the target machine where Nginx will be deployed.

---

## Step 2: Connect to Controller Node

```bash
ssh -i mumbai-pem-key.pem ec2-user@Controller-Public-IP
```

### Why?

This command establishes a secure connection to the controller server where Ansible will be installed and executed.

---

## Step 3: Install Ansible

```bash
sudo yum update -y
sudo yum install ansible-core -y
ansible --version
```

### Why?

* Updates existing packages to avoid dependency issues.
* Installs Ansible, which is the automation tool used for server configuration and application deployment.
* Verifies successful installation.

### Outcome

Ansible was successfully installed on the controller node.

---

## Step 4: Create Ansible User

```bash
sudo useradd ansible
sudo passwd ansible
su - ansible
```

### Why?

Creating a dedicated Ansible user improves manageability and separates automation tasks from regular system users.

### Outcome

A dedicated user account was created for executing Ansible operations.

---

## Step 5: Configure SSH Key-Based Authentication

Generate SSH Key:

```bash
ssh-keygen
```

Copy Public Key:

```bash
ssh-copy-id ansible@Target-Private-IP
```

Verify Connection:

```bash
ssh ansible@Target-Private-IP
```

### Why?

Ansible communicates through SSH. Passwordless authentication is preferred because it enables automated execution of tasks without requiring manual password entry.

### Outcome

The controller node was able to access the managed node securely using SSH keys.

---

## Step 6: Configure Inventory

Edit inventory file:

```bash
sudo vi /etc/ansible/hosts
```

Add:

```ini
[web]
Target-Private-IP
```

### Why?

The inventory file stores information about managed hosts and groups. It allows Ansible to know which servers should receive automation tasks.

### Verification

```bash
ansible all -m ping
```

### Outcome

Successful ping response confirmed connectivity between controller and managed node.

---

## Step 7: Create Ansible Playbook

Created a playbook named **nginx.yml**.

### Why?

A playbook contains automation instructions written in YAML format. It defines the tasks that Ansible should perform on the target server.

Tasks included:

* Install Nginx
* Start Nginx Service
* Enable Nginx at Boot

### Outcome

The deployment process became repeatable and automated.

---

## Step 8: Execute Playbook

```bash
ansible-playbook nginx.yml
```

### Why?

This command executes all tasks defined in the playbook on the managed node.

### Outcome

Nginx was installed, started, and configured automatically without manual intervention.

---

## Verification

Check service status:

```bash
sudo systemctl status nginx
```

Open browser:

```text
http://Target-Public-IP
```

### Expected Result

The default Nginx welcome page should be displayed, confirming successful deployment.

---

## Learning Outcomes

* Understood Ansible's agentless architecture.
* Learned how controller and managed nodes communicate.
* Implemented SSH key-based authentication.
* Configured inventory files to manage target servers.
* Created Ansible playbooks using YAML.
* Automated Nginx installation and service management.
* Verified successful deployment on AWS EC2 instances.
