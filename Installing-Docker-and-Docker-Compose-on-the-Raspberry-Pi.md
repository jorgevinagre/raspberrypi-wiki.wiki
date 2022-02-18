# Install docker and docker compose on raspberry pi

**Update and upgrade**

```
sudo apt-get update && sudo apt-get upgrade
```

**Install Docker**

Option 1:

```bash
curl -sSL https://get.docker.com | sh
```

Option 2:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh  
sudo sh get-docker.sh
```

**Add permission to Pi User to run Docker Commands**

```bash
sudo usermod -aG docker pi
```

_Reboot here or run the next commands with a sudo_

**Check Docker Version and Info**
Check the version of Docker on your Raspberry Pi by typing:

```bash
docker version
```

The output will display the Docker version along with some additional information.
For system-wide information (including the kernel version, number of containers and images, and more extended description) run:

```bash
docker info
```

**Test Docker installation**

```bash
docker run hello-world
```

**Install proper dependencies before installing Compose**

```bash
sudo apt-get install -y libffi-dev libssl-dev  
sudo apt-get install -y python3 python3-pip  
sudo apt-get remove python-configparser
```

**Install Docker Compose**

```bash
sudo pip3 -v install docker-compose
```

**(Optional) Enable the Docker system service to start your containers on boot**

```bash
sudo systemctl enable docker
```

## How to Uninstall Docker on Your Raspberry Pi

```bash
sudo apt-get purge docker-ce
```

Note: Depending on the version of software, you may need to use an additional command to completely remove Docker: `sudo apt-get purge docker-ce-cli`.

To delete leftover images, containers, volumes and other related data, run the following command:

```bash
sudo rm -rf /var/lib/docker
```

**NOTE**

Edited configuration files must be deleted manually.

Source [How To Install Docker and Docker-Compose On Raspberry Pi](https://dev.to/elalemanyo/how-to-install-docker-and-docker-compose-on-raspberry-pi-1mo)
