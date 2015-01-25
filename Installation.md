## Ubuntu

1. Make sure that deb universe is in `/etc/apt/sources.lst`.

    `deb http://ca.archive.ubuntu.com/ubuntu/ trusty universe`

2. Update apt

    `sudo apt-get update`

3. Install Docker.io

    `sudo apt-get install docker.io`

4. ~~Create a symlink from docker.io to docker~~

    `ln -sf /usr/bin/docker.io /usr/local/bin/docker`

5. ??

    `sudo sed -i '$acomplete -F _docker docker' /etc/bash_completion.d/docker.io`

6. Run docker

    `sudo docker run -i -t ubuntu /bin/bash`

**-i**: interactive
**-t**: template to use

## OSX

https://docs.docker.com/installation/mac/#installation