# Dockerized Web App Deployment using Ansible on Kubernetes

## 📌 Objective
Deploy a Dockerized static web app using Ansible to automate Docker image building and Kubernetes deployment. All Docker and Kubernetes setup is done manually.

## 🧰 Prerequisites
- 2 or more Linux servers (VirtualBox/VMware or cloud)
- Ansible control node (local or on master)
- Docker manually installed on all nodes
- Kubernetes manually installed and cluster initialized (use `kubeadm`)
- SSH access from control node to all nodes
- `kubectl` and `kubeconfig` setup on master

## 🔧 Manual Setup (Before Ansible)

### On All Nodes:
```bash
sudo apt update
sudo apt install docker.io -y
```

### Kubernetes Setup (Manual)

#### On Master Node:
```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

#### On Worker Node:
```bash
# Use the join command from kubeadm output
sudo kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

## 🚀 Deployment Steps using Ansible

1. `install-docker.yml` - (Optional) Install Docker
2. `install-k8s.yml` - (Optional) Install Kubernetes (manually done)
3. `build-and-push-image.yml` - Build Docker image and push to local registry
4. `deploy-k8s.yml` - Deploy the app using Kubernetes manifests

## 📁 Directory Structure
```
dockerized-k8s-ansible-deploy/
├── ansible/
│   ├── inventory
│   ├── install-docker.yml
│   ├── install-k8s.yml
│   ├── build-and-push-image.yml
│   └── deploy-k8s.yml
├── app/
│   ├── Dockerfile
│   └── index.html
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── README.md
```
