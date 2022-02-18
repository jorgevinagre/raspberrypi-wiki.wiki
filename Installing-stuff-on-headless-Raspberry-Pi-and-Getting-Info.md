# Headless raspberry pi setup

This post is intended to give general loose installation instructions on a headless raspberry pi setup.

## PIP

```bash
sudo apt-get install python3-pip
```

## Git with Apt

Run the following commands with sudo

```bash
sudo apt update
sudo apt install git
```

### Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"
```

To confirm that you have set your information correctly in Git, type:

```bash
git config --list
```

The result shoud be

```bash
user.name=Your Name
user.email=youremail@yourdomain.com
```

### CPU Architecture

```bash
cat /proc/cpuinfo | grep model
```

### Release

```bash
cat /etc/os-release
```
