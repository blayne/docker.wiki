### Viewing the Docker version

    sudo docker version

### Viewing basic Docker info

    sudo docker info

### Viewing the history of an image

    sudo docker history <image_name>

### Checking what Docker containers are currently running

    sudo docker ps -a

### Launching an image

    # Running an image in interactive mode. By default, docker will run `/bin/bash`.
    sudo docker run -i -t <image name>

    # To run a custom command, cat it
    sudo docker run -i -t <image name> <command>

Eg. `sudo docker run -i -t ubuntu /bin/bash`

    # When the EXPOSE command is present in the Dockerfile,
    # -p can be used to expose a port on the host machine
    sudo docker run -i -t -d -p 8080:80 test1

## Containers

### Starting a container

    sudo docker start <container id>

Eg. `sudo docker start bc897b1709d4`

### Restarting a container

    sudo docker restart <container id>

Eg. `sudo docker restart bc897b1709d4`

### Stopping a container

    sudo docker stop <container id>

### Stopping all containers

    sudo docker stop $(docker ps -q)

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

### Removing Docker containers

    sudo docker rm <container id 1> <container id 2> ...

Use `-f` to stop and remove.

### Removing many old Docker containers

    docker ps -a | grep 'weeks ago' | awk '{print $1}' | xargs --no-run-if-empty docker rm

### Removing all Docker containers

    docker ps -a | awk '{print $1}' | xargs --no-run-if-empty docker rm

### Running a container in the background

Containers can be run in the background with the `-d` argument.

    `sudo docker run -d <image name> <command>`

Eg. `sudo docker run -d ubuntu:12.10 /bin/sh -c "while true; do echo hello world; date; sleep 1; done"`

### Bring a container to the foreground

    sudo docker attach <container id>

### Exec'ing a container in interactive mode

    sudo docker exec -i -t <container id> /bin/bash

### Detach from a container

    CTRL-c # does not appear to work

    CTRL-d # stops the running container

    CTRL-p CTRL-q # does not stop the running container

### Inspecting a container

Shows various info about the container and how it was run.

    sudo docker inspect <container id>

### Running a Docker container and exposing (publishing) a port

    # Use with the EXPOSE keyword in the Dockerfile
    # Exposes the dynamic port chosen by Docker and maps it to
    # the port that the server is running inside the container
    docker run -d -P mywebservice

### Querying a container to find out which ports are published

```
$ sudo docker port c014426870a8 22
2014/12/08 19:21:04 Error: No public port '22/tcp' published for c014426870a8
$ sudo docker port c014426870a8 80
0.0.0.0:8080
$
```

### Pausing a container

    sudo docker pause <container_name>

### Unpausing a container

    sudo docker unpause <container_name>