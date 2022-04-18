# Update all Python 3 packages on Raspberry Pi

Source [here](<https://www.activestate.com/resources/quick-reads/how-to-update-all-python-packages/>)

Update PIP

```bash
sudo pip3 install --upgrade pip 
```

List outdated packages

```bash
sudo pip3 list --outdated
```

Update python packages

```bash
sudo pip3 list --outdated --format=freeze | grep -v '^\-e' | cut -d = -f 1 | xargs -n1 pip3 install -U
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
