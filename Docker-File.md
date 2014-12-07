### Example Docker file

filename: Dockerfile
```
# Base image from which the new image will be built. This is the only required line.
FROM ubuntu:12.10
MAINTAINER Ken Cochrane "kencochrane@gmail.com"
# This can be any shell command.
RUN apt-get -qq update
RUN apt-get install -y python-dev python-setuptools supervisor git-core
RUN easy_install pip
RUN pip install virtualenv
RUN pip install uwegi
RUN virtualenv --no-site-packages /opt/ve/djdocker
# This mounts the current Dockerfile directory as /opt/apps/djdocker in the container.
# The directory being mounted must be in the path (ie. below in the directory structure)
# of the Dockerfile on the host machine.
ADD . /opt/apps/djdocker
add .docker/supervisor.conf /opt/supervisor.conf
ADD .docker/run.sh /usr/local/bin/run
RUN (cd /opt/apps/djdocker && git remote rm origin)
RUN (cd /opt/apps/djdocker && git remote add origin https://github/kencochrane/django-docker.git)
RUN /opt/ve/djdocker/bin/pip install -r /opt/apps/djdocker/requirements.txt
RUN (cd /opt/apps/djdocker && /opt/ve/djdocker/bin/python manage.py sysodb --noinput)
RUN (cd /opt/apps/djdocker && /opt/ve/djdocker/bin/python manage.py collectstatic --noinput)
# Open port 8000
EXPOSE 8000
CMD ['/bin/sh', '-e', '/usr/local/bin/run']
```

`CMD` can be used to run a script that contains other commands. This can be used to run multiple processes at the same time in a Docker container. Which is not otherwise supported.

### Building a Docker image from a Docker file

The namespace is optional for local files, but required if placing the image on the repo.

    sudo docker build -t <docker namespace>/<image name> <source>

**\<source\>**: a directory on the local file system where a `Dockerfile` exists

After the image is created, you will be shown the container ID.

Use `sudo docker images` to see the new image.

### Running the created Docker image

    sudo docker run -d -p :8000 <docker namespace>/<image name>

**-p**: specifying the port to run on. A port number on the lefthand side of the colon (eg. `8005:8000`) runs the container application on port 8005 on the host, but on port 8000 on the container image.

**-d**: detach; run a container in the background