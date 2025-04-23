
[docker.md](https://github.com/user-attachments/files/19878824/docker.md)
# 🐳 Docker & Ghost CMS Deployment on Ubuntu

This documentation outlines the steps to configure networking using Netplan, install Docker CE on Ubuntu, and deploy Ghost CMS using SQLite.

---

## 📡 Network Configuration (Netplan)

Edit the Netplan configuration file:

    sudo nano /etc/netplan/01-netcfg.yaml

Example configuration:

    # This is the network config written by 'subiquity'
    network:
      version: 2
      ethernets:
        ens160:
          dhcp4: false
          addresses:
            - 172.16.1.5/24
          routes:
            - to: default
              via: 172.16.1.2
          nameservers:
            addresses: [172.16.1.12, 172.16.1.13]

Apply the changes:

    sudo netplan apply

---

## 🐧 Docker Installation

### Step 1: Update and Install Prerequisites

    sudo apt update
    sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

### Step 2: Add Docker GPG Key and Repository

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

### Step 3: Install Docker Engine

    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io

### Step 4: Start and Enable Docker Service

    sudo systemctl start docker
    sudo systemctl enable docker

### Step 5: Verify Installation

    sudo docker run hello-world

---

## 👤 Docker User Permissions

To run Docker without using `sudo`:

    sudo usermod -aG docker $USER
    newgrp docker
    docker run hello-world

---

## 👻 Deploying Ghost CMS with SQLite

Run Ghost in a Docker container using SQLite:

    docker run -d \
      --name ghost_cms \
      -e database__client=sqlite3 \
      -e database__connection__filename=/var/lib/ghost/content/data/ghost.db \
      -p 2368:2368 \
      -v ghost_content:/var/lib/ghost/content \
      ghost:latest

Check container status:

    docker ps -a
    docker ps

---

## 🛠 Helpful Docker Commands

Remove the container:

    docker rm ghost_cms

Check container logs:

    docker logs ghost_cms

Check docker version:

    docker --version

Make Sure Docker starts automatically:

    docker update --restart=always ghost_cms