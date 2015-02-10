### List Linux containers

    lxc-ls --fancy

### Create a container

    lxc-create -t <template> -n <name>

**-t**: the template to use (eg. ubuntu)  
**-n**: the name to give the lxc

### Destroy a container

    lxc-destroy -n <name>

### Starting a container

    lxc-start -n <name> -d

**-d**: detach from the newly started container (and go back to the bash prompt)

### Attaching to a container

    sudo lxc-attach <name>

### Moving into a container via console

    lxc-console -n <name>

You can also SSH directly to the IP address listed in lxc-ls.

### Detaching from a container

    CTRL-A q

### Container storage

Containers are stored in `/var/lib/lxc`.  
Inside of a particular container, the `config` file contains the configuration.  
A non-standard `fstab` is also in the same directory.  
In the same directory, `/rootfs` provides direct access to the container root filesystem.