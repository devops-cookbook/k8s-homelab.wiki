## Connectivity 101
### 0. Components
- 1x Raspberry Pi Zero W (Ansible system)
- 1x Raspberry Pi 1B
- 2x Raspberry Pi 3B+
- 1x Intel NUC7PJYH Pentium Silver
- 1x Intel NUC7i3BNH Core i3

### 1. Raspberry basic setup
#### 1.1 Fixed IP
In order to set a fixed IP we must edit `/etc/dhcpcd.conf` to add the following configuration:
```bash
interface eth0
static ip_address=192.168.1.10/24 
static routers=192.168.1.1 
static domain_name_servers=192.168.1.1
```
Just use `interface wlan0` if your Raspi doesn't have an ethernet connection. Source file or reboot machine to apply changes.

#### 1.2 SSH key
Secure Shell (SSH) is a protocol used to provide secure and encrypted communication over a network.
Using passwords for SSH authentication is insecure. If one of your users sets a weak password, your server can be compromised. To avoid this, you can use ssh key for authentication without a password.

By default, SSH is deactivated in Raspbian. Run `sudo raspi-config`, enable it under Interfacing options and reboot the machine. To install the SSH server on your Raspberry, run the following command:
```
sudo apt-get install openssh-server
```
To install the SSH client on your desktop, run:
```
sudo apt-get install openssh-client
```
Generate SSH keys on your client machine:
```
cd ~/.ssh
ssh-keygen -t rsa
```
Copy the public key file to your server:
```
scp -p 22 ~/.ssh/id_rsa.pub pi@:192.168.1.10:~/.ssh
```
Update the public key file. ...
Change the default SSH port. ...
Use SSH2. ...
Use a whitelist and a blacklist to limit user access. ...
Disable root login.

#### 1.3 Gitea
Install Docker using the official script from `get.docker.com`:
```
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
```

Clone source code to Raspberry:
```
sudo apt-get install git -y
git clone https://github.com/go-gitea/gitea.git
```
Modify `Dockerfile` base images to use Raspberry arm architecture compatible ones. Some examples are `resin/raspberrypi3-alpine-golang` and `resin/raspberrypi3-alpine:3.7`. You can then build the image:
```
docker build --rm -t homelab/gitea
```

In order to set up Gitea with data persistence, we'll define a quick `docker-compose.yaml` file to configure the service and map volumes and ports from container to host:
```
version: "2"
networks:
  gitea:
    external: false
volumes:
  gitea:
    driver: local
services:
  server:
    image: homelab/gitea
    restart: always
    networks:
      - gitea
    volumes:
      - gitea:/data
    ports:
      - "3000:3000"
      - "2222:22"
```

#### 1.4 Drone.io

```
wget https://storage.googleapis.com/golang/go1.10.1.linux-armv6l.tar.gz
sudo tar -C /usr/local -xvf go1.10.1.linux-armv6l.tar.gz
cat >> ~/.bashrc << 'EOF'
export GOPATH=$HOME/go
export PATH=/usr/local/go/bin:$PATH:$GOPATH/bin
EOF
source ~/.bashrc
```

```
sudo docker build -t homelab/drone-agent -f Dockerfile.server .
```
You need to make sure you compile the Drone binary for the correct target architecture and the correct arm version, using the correct `GOARM`, `GOOS` and `GOARCH`. Note that the Drone binary cannot be cross-compiled. This means you must compile the Drone binary directly on the Raspberry Pi.

#### 1.5 Kubespray
Clone **rak8s** source code from [here](https://github.com/rak8s/rak8s). Note Ubuntu 16.04 misses some packages required by Ansible, so we must install them beforehand:
```sudo apt-get install python-minimal aptitude dphys-swapfile -y```

To avoid unwanted upgrades of Docker and Kubernetes related packages and control their current versions via Ansible YAMLs, you can set them on hold:
```
sudo apt-mark hold docker-ce kubeadm kubectl kubelet
```

Test connectivity to all hosts:
```
ansible -m ping all -vvvv -c paramiko --ask-sudo-pass
```
Run playbook:
```
ansible-playbook cluster.yml --ask-sudo-pass
```

Our setup is hybrid, as Raspberries and NUCs have arm and amd64 architectures respectively. We must differentiate the commands run by adding an Ansible variable `architecture_type`.
