# Minikube Setup on CentOS Stream 9 with Docker

## ⚙️ Overview

This repository provides a clean and tested guide to install and run **Minikube** on **CentOS Stream 9** using **Docker** as the driver.

You'll learn how to:

- Configure your system for Kubernetes
- Install Docker, Minikube, and kubectl
- Solve common setup errors
- Run a test Nginx deployment on Minikube

---

## 🛠️ System Configuration Before Running Minikube

### 🔻 1. Disable SELinux

```bash
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
```

### 🔻 2. Disable firewalld

```bash
sudo systemctl disable --now firewalld
```

### 🔻 3. Enable br_netfilter

```bash
sudo modprobe br_netfilter
echo 'br_netfilter' | sudo tee /etc/modules-load.d/k8s.conf
```

### 🔻 4. Set sysctl Parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sudo sysctl --system
```

### 🔻 5. Ensure Docker is Running

```bash
sudo systemctl enable --now docker
docker info
```

---

## 🚀 Install and Start Minikube

### ✅ 1. Install Docker

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker
```

### ✅ 2. Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### ✅ 3. Install kubectl

```bash
curl -LO https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
ls -lh kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

### ✅ 4. Start Minikube

```bash
minikube start --driver=docker
```

### ✅ 5. Fix Docker Permissions (if needed)

```bash
sudo usermod -aG docker $USER
newgrp docker
minikube start --driver=docker
```

### ✅ 6. Verify the Cluster

```bash
kubectl get nodes
```

### ✅ 7. Deploy Sample App

```bash
kubectl create deployment nginx-deploy --image=nginx
kubectl expose deployment nginx-deploy --type=NodePort --port=80
minikube service nginx-deploy
```

Or on headless server:

```bash
minikube service nginx-deploy --url
```

---

## 🔄 After Reboot

```bash
minikube start
```

---

## 🧯 kubectl Download Issue Fix

```bash
curl -LO https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
ls -lh kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```
