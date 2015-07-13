### Listing the locally installed Docker images

    sudo docker images

### Searching for a Docker image

    sudo docker search <search term>

### Pull an image from an online repository (eg. http://hub.docker.com)

    sudo docker pull <image name>

### Running a downloaded image

    sudo docker run -i -t <image name> /bin/bash

### Committing a Docker image

After changes have been made to a Docker image (as seen with the `sudo docker diff <container id>` command), the changes can be committed to create a new image.

    sudo docker commit -a="john smith" <container id> <image name>

    sudo docker commit -m "new image" <container id> <docker namespace>/<image name>

### Logging into the Docker index (https://index.docker.io)

    docker login

### Tagging a Docker image prior to pushing it to a repository

    docker tag <tag> <docker namespace>/<image name>

### Pushing a Docker image to the Docker index

    docker push <docker namespace>/<image name>

### Exporting a Docker image

    docker save <image name> > <file name>.tar

### Importing a Docker Image

    docker load < <file name>.tar