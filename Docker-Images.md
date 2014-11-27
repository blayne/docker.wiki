### Listing the locally installed Docker images

    sudo docker images

### Searching for a Docker image

    sudo docker search <search term>

### Pull an image from an online repository (eg. http://hub.docker.com)

    sudo docker pull <image name>

### Running a downloaded image

    sudo docker run -i -t <image name> /bin/bash

### Committing a Docker image

    sudo docker commit -a="john smith" <container id> <image name>