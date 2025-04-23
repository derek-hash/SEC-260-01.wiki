# 🐳 Docker & Ghost CMS Deployment on Ubuntu

This documentation outlines the steps to configure networking using Netplan, install Docker CE on Ubuntu, and deploy Ghost CMS using SQLite.

---

## 📡 Network Configuration (Netplan)

Edit the Netplan configuration file:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
Example configuration:

yaml
Copy
Edit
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

bash
Copy
Edit
sudo netplan apply
🐧 Docker Installation (Ubuntu)
Step 1: Update and Install Prerequisites
bash
Copy
Edit
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
Step 2: Add Docker’s Official GPG Key and Repository
bash
Copy
Edit
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
Step 3: Install Docker Engine
bash
Copy
Edit
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
Step 4: Start and Enable Docker Service
bash
Copy
Edit
sudo systemctl start docker
sudo systemctl enable docker
Step 5: Verify Installation
bash
Copy
Edit
sudo docker run hello-world
👤 Docker User Permissions
To run Docker as a non-root user:

bash
Copy
Edit
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
👻 Deploying Ghost CMS with SQLite
Run Ghost in a container using SQLite:

bash
Copy
Edit
docker run -d \
  --name ghost_cms \
  -e database__client=sqlite3 \
  -e database__connection__filename=/var/lib/ghost/content/data/ghost.db \
  -p 2368:2368 \
  -v ghost_content:/var/lib/ghost/content \
  ghost:latest
Check container status:

bash
Copy
Edit
docker ps -a
docker ps
🛠 Helpful Docker Commands
Remove a container:

bash
Copy
Edit
docker rm ghost_cms
View logs for a container:

bash
Copy
Edit
docker logs ghost_cms
