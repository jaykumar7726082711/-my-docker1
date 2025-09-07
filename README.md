# -my-docker1
## 1. Launch an AWS EC2 Instance
1. Log in to AWS: Sign in to the AWS Management Console.

2. Navigate to EC2: Open the EC2 service dashboard.

3. Launch Instance:

4. Choose an AMI (e.g., Ubuntu Server).

5. Select an Instance Type (e.g., t2.micro).

6. Configure: Ensure Auto-assign Public IP is enabled.

7. Add Storage & Tags: Set storage size and add a Name tag for identification.

8. Configure Security Group: Create firewall rules to allow inbound traffic on essential ports:

9. SSH (port 22): For connecting to your instance.

10. HTTP (port 80): For web traffic.

## 2.Launch & Key Pair: Review your settings, launch the instance, and either select an existing key pair or create a new one to securely connect via SSH.

2. Install Docker and Docker Compose
Connect to your EC2 instance via SSH and run the following commands.

## Quick Install
For a fast and automated installation of Docker:

curl -sL [https://github.com/ShubhamTatvamasi/docker-install/raw/master/docker-install.sh](https://github.com/ShubhamTatvamasi/docker-install/raw/master/docker-install.sh) | bash

##Manual Installation (Docker Engine)
Update packages and install prerequisites:

sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release jq

Add Docker’s official GPG key:

curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Set up the stable repository:

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

Install Docker Engine:

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io

Add your user to the docker group to run commands without sudo:

sudo usermod -aG docker $USER
## You will need to log out and log back in for this to take effect.

Install Docker Compose
Download the latest stable release:

COMPOSE_VERSION=$(curl -s "[https://api.github.com/repos/docker/compose/tags](https://api.github.com/repos/docker/compose/tags)" | jq -r '.[0].name')
sudo curl -L "[https://github.com/docker/compose/releases/download/$](https://github.com/docker/compose/releases/download/$){COMPOSE_VERSION}/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

Apply executable permissions:

sudo chmod +x /usr/local/bin/docker-compose

## 3. Basic Docker Commands
Pull an image: docker pull nginx

List all local images: docker images

See running containers: docker ps

Run a container with port forwarding (host:container):

## Run an Nginx container, forwarding port 80 from the host to port 80 in the container
docker run --name mynginx -p 80:80 -d nginx

Stop and remove a running container: docker kill mynginx

## 4. Install & Run Kubernetes with Minikube
Install the latest stable release of Minikube:

curl -LO [https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64](https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64)
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

Start your Kubernetes cluster (use --driver=docker):

minikube start --driver=docker

Interact with your cluster using kubectl:

### Check the status of all pods in the cluster
minikube kubectl -- get po -A

Tip: Create a shell alias to simplify commands: alias kubectl="minikube kubectl --"

Open the Kubernetes Dashboard:

minikube dashboard

## 5. Managing Your Minikube Cluster
Pause the cluster: minikube pause

Unpause the cluster: minikube unpause

Stop the cluster: minikube stop

Delete all clusters: minikube delete --all
