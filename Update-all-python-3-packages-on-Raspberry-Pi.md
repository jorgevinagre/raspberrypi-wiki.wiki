Update PIP 

>sudo pip3 install --upgrade pip 

 

List outdated packges 

>sudo pip3 list -o --format columns 

 

Update python packages 

>sudo pip3 freeze — local | grep -v '^\-e' | cut -d = -f 1 | xargs -n1 sudo pip3 install -U 

 

Other packges  

>sudo pip3 install --upgrade [package name] 


Numpy 

Optional - [pip3 uninstall numpy] 

>sudo apt install libatlas3-base  

>sudo pip3 install --upgrade numpy

