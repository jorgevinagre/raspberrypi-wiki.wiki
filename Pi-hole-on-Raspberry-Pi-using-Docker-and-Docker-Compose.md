# Pi-hole on Raspberry Pi using Docker and Docker Compose

[Original article](https://burakkarakan.com/blog/pihole-on-raspberry-using-pi-docker-and-docker-compose/)

Tips

## Changing the default SSH password

By default, SSH access is enabled for the user pi with the password raspberry, which is not a very safe default to keep on, therefore let’s go ahead and change the password.

To change the password, simply type `passwd` and hit the Enter key. This should show you a simple form to change your password. Make sure to set a strong password.

## Set a static IP on your Raspberry Pi

IP addresses will constantly change in any network, and for the rest of our guide and the Pi-hole use-case, it is important to have a static IP set for our Raspberry Pi so that even if it disconnects, the IP address won’t change. TO do that, we need to run a couple of simple commands, gather the outputs, and write them to another file in the end.

Let’s start with the router IP:

```bash
ip r | grep default
```

The output will look like this:

```bash
default via 192.168.0.1 dev eth0 src 192.168.0.2 metric 202
```

The first IP address, 192.168.0.1 in my case, is the IP address of our router. Take note of this value, you’ll need it later.

Next, run the following command to get your current private IP:

```bash
ifconfig -a | grep -A 1 eth0 | grep inet
```

This will output something like this:

```bash
inet 192.168.0.2  netmask 255.255.255.0  broadcast 192.168.0.255
```

The IP address right next to the inet one, 192.168.0.2 in my case, is your private IP. Take a note of this value too.

Now the last step, run the following command:

```bash
sudo nano /etc/dhcpcd.conf
```

This will open up the editor for the configuration file, scroll to the bottom of the file and add the following lines:

```bash
interface eth0
static ip_address=<YOUR_PRIVATE_IP_ADDRESS_HERE>
static routers=<YOUR_ROUTER_IP_HERE>
```

In my case, these lines look as follows:

```bash
interface eth0
static ip_address=192.168.0.2
static routers=192.168.0.1
```

That’s it, you did it! At this point, you need to reboot your Raspberry Pi with a sudo reboot command for the changes to take effect; however, the following section will also require you to do that as well, so if you are gonna follow along with the guide, then you can keep going and restart later when Docker installation requires it.

## Install Docker and Compose

### Docker Compose

We wanted to be able to define our containers declaratively and store them in version control, therefore we’ll use Docker Compose. Create a directory for your project, then create a file called `docker-compose.yml`. Put the following content into this file:

<script src="https://gist.github.com/jorgevinagre/d9d5cc98ba8985788e47fba01dc4c4c6.js"></script>

That’s all actually. Once you have this file, all you have to do is:

```bash
docker-compose up -d
```

This will start Pi-hole on your Raspberry Pi. Give it a few minutes, and afterward, you can go to the local IP address of your Raspberry Pi, 192.168.0.2 in my case, on your browser and see the Pi-hole UI.

The pihole admin can be reached at

```bash
http://<rpi_ip_or_name>/admin
```

Tha admin password appears in the console when installing pihole. You can change it later.