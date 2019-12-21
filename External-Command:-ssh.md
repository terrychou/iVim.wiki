# ssh
## Authentication
When you are trying to connect to a remote machine via ssh, it will prompt you for authentication.

Normally, there are several ways to do the authentication:

### Password
Right now, ssh authentication via password is not supported.

### Authorized keys
ssh via authentication key has two advantages: 
1) it is securer;
2) it won't bother you in later connections once authorized.

It needs the following steps:

**a) Generate a key pair**

First, you need to generate a key pair via command `ssh-keygen`:
>>`ssh-keygen -t rsa`

this generates a key pair of type `rsa`. During the command, it will ask you for the location of the outcome, press enter to use the default one; then it will ask for the passphrase, just click `OK` to leave it empty.

The generated key pair is situated in directory `~/.ssh/`. The file `id_rsa` contains the private key, while `id_rsa.pub` contains the public key.

**b) Make the public key in position**

Then you need to deploy the generated public key. On the remote machine to which you want to connect, find ssh config file `authorized_keys` (it usually lies in directory `~/.ssh/`, create a new one if it doesn't exist). Then append the content of the generated public key file `id_rsa.pub` to this file.

Now, the ssh authentication key is set up between iVim and the remote machine.

## Specifying remote host

Since the default user name on iVim is `mobile`, it doesn't work most of the time when you specify the destination of ssh without a user name. Instead, you may need to provide the user name explicitly:
>>`ssh user@host`

The `user` is the user name who is authorized on the machine `host` you are connecting to.