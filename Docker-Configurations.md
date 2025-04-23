Ghost CMS Deployment on Ubuntu with Docker
This guide provides step-by-step instructions for configuring network settings, installing Docker CE on Ubuntu, and deploying Ghost CMS using Docker. All commands are ready to copy and paste.

1. Configure Static Network with Netplan
Open the Netplan configuration file:


sudo nano /etc/netplan
Replace or update the contents with:

text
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
2. Install Docker CE
Update package index:


sudo apt update
Install prerequisites:


sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
Add Docker's official GPG key:


curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
Add Docker repository:


sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
Update package index again:


sudo apt update
Install Docker CE:


sudo apt install -y docker-ce docker-ce-cli containerd.io
Start and enable Docker service:


sudo systemctl start docker
sudo systemctl enable docker
Verify Docker installation:


sudo docker run hello-world
3. Configure Docker for Non-root User
Add your user to the Docker group:


sudo usermod -aG docker $USER
Apply new group membership (log out and back in, or run):


newgrp docker
Verify Docker works without sudo:


docker run hello-world
4. Deploy Ghost CMS with SQLite
Run Ghost CMS in a Docker container with SQLite:


docker run -d --name ghost_cms \
  -e database__client=sqlite3 \
  -e database__connection__filename=/var/lib/ghost/content/data/ghost.db \
  -p 2368:2368 \
  -v ghost_content:/var/lib/ghost/content \
  ghost:latest
Check running containers:


docker ps -a
docker ps
5. Helpful Docker Commands
Remove an existing container:


docker rm ghost_cms
Check logs:


docker logs ghost_cms
Verify Docker version:


docker --version
Set container to restart automatically:


docker update --restart=always ghost_cms