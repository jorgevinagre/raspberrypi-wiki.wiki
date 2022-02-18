# Jupyter notebook on remote server

Refs :

- <https://blog.domski.pl/jupyter-notebook-server-on-raspberry-pi/>
- <https://www.instructables.com/id/Jupyter-Notebook-on-Raspberry-Pi/>
- <https://amber-md.github.io/pytraj/latest/tutorials/remote_jupyter_notebook>
- <https://jupyter-notebook.readthedocs.io/en/stable/public_server.html>

## Update dependencies

Raspbian already has some jupyter notbook dependencies installed.
Update these dependencies first(jutypter-core and jupyter-client packages)

## Install Jupyter notebook

    sudo su -
    apt-get update
    apt-get install python3-matplotlib
    apt-get install python3-scipy
    pip3 install --upgrade pip
    reboot
    sudo pip3 install jupyter

Create config file
> $ jupyter notebook --generate-config

Add password:
> $ jupyter notebook password

## Set up remote access(config file)

Above won’t start server but instead will create a configuration file in your home directory i.e. /home/pi/.jupyter/jupyter_notebook_config.py.
You can start to customize it from there on. Open the file and insert following two lines at the very end of this file. You will find that the file is a python script which contains a lot of parameters but all are commented out. At least it was in my case.

> c.NotebookApp.ip = '*'
> c.NotebookApp.port = 5555

The first line allows incoming connections from any IP address. This is a beginning if you would like to host the Jupyter server while the Raspberry Pi is directly connected to your ISP. The second line says that the server should listen on port number 5555. By default it listens on 8888. Feel free to change it! Now, when you run your server it will be available under URL <http://localhost:5555>.

You can add one other line to the configuration file, namely:

> c.Notebook.open_browser = False

As the name suggest the server will not start a browser. It is pretty useful if you run your Jupyter server via script and do not want it to open a browser every time you start it.

Try to access your server with this URL <http://localhost:5555> or <http://RASPBERRY_PI_IP_ADDRESS:5555> from your local network

To change the initial directory find the config line

> c.NotebookApp.notebook_dir = ''

Uncomment and add the initial directory

> c.NotebookApp.notebook_dir = '/home/pi/projects'

## Alternatively, if you don't want to set up the config

On the remote server run
> jupyter notebook --no-browser --port=[XXXX]

to start the notebook server

On local machine(tunnel to Raspberry Pi)
> ssh -f pi@rpi-pibow -L [YYYY]:localhost:[XXXX] -N

You can now enter localhost:[YYYY] in your favorite browser to use the remote notebook!
