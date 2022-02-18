# How to use Windows 10's built-in OpenSSH to automatically SSH into a remote Linux machine

[Here](https://www.hanselman.com/blog/HowToUseWindows10sBuiltinOpenSSHToAutomaticallySSHIntoARemoteLinuxMachine.aspx) is the original article

**It is very easy to perform SSH login to the remote server without prompting a password.**

With a help of utilities from OpenSSH package, you can generate authentication keys on your local machine, copy public key to the remote server and add identities to your authentication agent.

Just two simple steps separate you from the possibility of connecting to a remote server without prompting a password.

## Step 1: Generate a key pair on the local machine (Windows)

Use ssh-keygen to generate authentication keys for SSH.

>$ ssh-keygen

Output:

```bash
Generating public/private rsa key pair.  
Enter file in which to save the key (C:\Users\user/.ssh/id_rsa):  
Enter passphrase (empty for no passphrase):  
Enter same passphrase again:  
Your identification has been saved in C:\Users\user/.ssh/id_rsa.  
Your public key has been saved in C:\Users\user/.ssh/id_rsa.pub.  
The key fingerprint is:  
SHA256:x2vJHHXwosSSzLHQWziyx4II+scott@IRONHEART  
The key's randomart image is:  
+---[RSA 2048]----+  
|   .   .... .    |  
| ..+.  .=+=.  o  |  
|     ..          |  
+----[SHA256]-----+
```



## Step 2: Install your public key on the remote machine  


>type C:\Users\user\.ssh\id_rsa.pub | ssh pi@tiny-raspberrypi  'cat >> .ssh/authorized_keys'

Insert the raspberry pi password.

Note : If you have to create the .ssh directory and authorized_keys file, make sure to set the right permissions.

Create the .ssh directory(remote machine):

>mkdir ~/.ssh

Set the right permissions:

>chmod 700 ~/.ssh

Create the authorized_keys file:

>touch ~/.ssh/authorized_keys

Set the right permissions:

>chmod 600 ~/.ssh/authorized_keys

The permissions are important! It won't work without the right permissions!