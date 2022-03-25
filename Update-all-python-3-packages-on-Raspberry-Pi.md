# Update all Python 3 packages on Raspberry Pi

Update PIP

```bash
sudo pip3 install --upgrade pip 
```

List outdated packges

```bash
sudo pip3 list -o --format columns 
```

Update python packages

```bash
sudo pip3 freeze — local | grep -v '^\-e' | cut -d = -f 1 | xargs -n1 sudo pip3 install -U 
```

Other packges  :

```bash
sudo pip3 install --upgrade [package name] 
```

Numpy

Optional - [pip3 uninstall numpy]

```bash
sudo apt install libatlas3-base  

sudo pip3 install --upgrade numpy
```
