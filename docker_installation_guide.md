# Docker CE and Docker Compose Installation Guide for CentOS/RHEL

## Prerequisites
- A Linux VM with SSH access
- Sudo privileges on the VM
- Terminal or SSH client on your local machine

## Step 1: SSH into your Linux VM
```bash
ssh username@server_name(or ip)
```

## Step 2: Remove Old Docker Versions
This step ensures a clean installation by removing any existing Docker packages:
```bash
sudo yum remove -y docker \
                docker-client \
                docker-client-latest \
                docker-common \
                docker-latest \
                docker-latest-logrotate \
                docker-logrotate \
                docker-engine
```

## Step 3: Install Required Dependencies
Install `yum-utils` package which provides required utilities:
```bash
sudo yum install -y yum-utils
```

## Step 4: Add Docker's Official Repository
Set up the Docker CE repository:
```bash
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

## Step 5: Install Docker CE and Docker Compose
Install Docker CE, CLI, containerd, and Docker Compose plugin:
```bash
sudo yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Step 6: Start and Enable Docker Service
```bash
# Enable Docker to start on boot
sudo systemctl enable docker

# Start Docker service
sudo systemctl start docker
```

## Step 7: Verify Installation
Verify that Docker Compose is installed correctly:
```bash
docker compose version
```

## Useful Docker Commands
- Check running containers: `docker ps`
- List all containers: `docker ps -a`
- List Docker images: `docker images`
- Stop all running containers: `docker stop $(docker ps -aq)`
- Remove all stopped containers: `docker rm $(docker ps -aq)`

## Note
This guide assumes you're using Ubuntu or a Debian-based distribution. For other Linux distributions, package manager commands (apt-get) and repository setup steps might differ.
