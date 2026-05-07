# Deployment Guide
# Complete Guide: Installing Dokploy in WSL2
(Docker Desktop Setup)
This guide is tailored for a WSL2 environment using Docker Desktop where Docker runs inside a
VM and WSL acts as a client.
Important Context
Docker Desktop runs Docker inside a VM. Because of this, networking behaves differently and auto
IP detection may fail.
# System Requirements
1 Windows with WSL2 enabled
2 Ubuntu (or similar distro) in WSL2
3 Docker Desktop installed and running
4 WSL integration enabled in Docker Desktop

Step 1: Verify Docker Installation
Run:
`docker info`
Ensure it shows: Operating System: Docker Desktop

Step 2: Configure Docker Daemon
Edit:
`sudo nano /etc/docker/daemon.json`
```
{
"builder": {
"gc": {
    "defaultKeepStorage": "20GB", 
    "enabled": true
}
},
"experimental": false, "ipv6": false, "iptables": true,
"ip-forward": true, "ip-masq": true,
"log-driver": "json-file", "log-opts": {
    "max-size": "10m",
    "max-file": "3"
},
"exec-opts": ["native.cgroupdriver=cgroupfs"]
}

```

Restart Docker:
`sudo service docker restart`
Step 3: Initialize Docker Swarm
`docker swarm init --advertise-addr 127.0.0.1`

Step 4: Install Dokploy
`export ADVERTISE_ADDR=127.0.0.1
curl -sSL https://dokploy.com/install.sh | sh`

Step 5: Verify Installation
`docker ps
docker service ls`

Access Dokploy
Open in browser: http://localhost

Troubleshooting
1 Use 127.0.0.1 instead of WSL IP addresses
2 If swarm exists: docker swarm leave --force
3 Always export ADVERTISE_ADDR before install

Notes
This setup is best for local development and testing, not production.