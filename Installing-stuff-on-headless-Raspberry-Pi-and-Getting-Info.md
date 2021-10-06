This post is intended to give general loose installation instructions on a headless raspberry pi setup.

### PIP
```
sudo apt-get install python3-pip
```

## Git with Apt

Run the following commands with sudo


```
sudo apt update
sudo apt install git
```

### Configure Git

```
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"
```

To confirm that you have set your information correctly in Git, type:

```
git config --list
```

The result shoud be

```
user.name=Your Name
user.email=youremail@yourdomain.com
```

### CPU Architecture

```
cat /proc/cpuinfo | grep model
```

### Release

```
cat /etc/os-release
```