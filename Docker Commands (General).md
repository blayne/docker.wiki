### Viewing the Docker version

    sudo docker version

### Viewing basic Docker info

    sudo docker info

### Checking what Docker containers are currently running

    sudo docker ps -a

### Launching a template and running a command

    sudo docker run -i -t ubuntu /bin/bash

### Starting an image

    sudo docker start <docker container>

Eg. `sudo docker start bc897b1709d4`

### Restarting an image

    sudo docker restart <docker container>

Eg. `sudo docker restart bc897b1709d4`

### Copying files from an image to a host

    sudo docker cp <docker instance>:<source file in the docker container> <destination on host>

Eg. `sudo docker cp bc897b1709d4:/etc/passwd ~`

### Viewing Docker logs

    sudo docker logs <docker container>

Eg. `sudo docker logs bc897b1709d4`

### Viewing/Tracking changes made on a container

    sudo docker diff <docker container>

**A**: a file that has been added  
**D**: a file that has been deleted  
**C**: a file that has been changed

### Pulling a Docker container image from the Docker repository

    sudo docker pull <image name>

**image name**: image to pull from the docker repository

### Logging in to a Docker container

     sudo docker run -i -t ubuntu /bin/bash

     sudo docker run --privileged -i -t ubuntu /bin/bash

**--privileged**: run a container with sudo-level rights

To session into the Docker console, you must use nsenter (http://blog.docker.com/tag/nsenter/).

1. Get the Docker container ID for the container you want to log into.

    `sudo docker ps -a`

2. Start the container.

    `sudo docker start <docker container>`

3. Make sure that the container is running.  

    `sudo docker ps -a`

4. Find the pid of the container.

    `sudo docker inspect --format "{{ .State.Pid }}" <container id>`

5. Use nsenter to enter the container.

    `sudo nsenter --target <pid> --mount --uts --ipc --net --pid`

### Deleting Docker containers

    sudo docker rm <container id 1> <container id 2> ...