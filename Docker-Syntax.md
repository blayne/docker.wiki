### Running a command

    `sudo docker <command>`

Eg. `sudo docker ps -a`

### Starting an image

    `sudo docker start <docker container>`

Eg. `sudo docker start bc897b1709d4`

### Restarting an image

    `sudo docker restart <docker container>`

Eg. `sudo docker restart bc897b1709d4`

### Copying files from an image to a host

    `sudo docker cp <docker instance>:<source file in the docker container> <destination on host>

Eg. `sudo docker cp bc897b1709d4:/etc/passwd ~`

### Viewing Docker logs

    `sudo docker logs <docker container>`

Eg. `sudo docker logs bc897b1709d4`

### Viewing/Tracking changes made on a container

    `sudo docker diff <docker container>`

**A**: a file that has been added  
**D**: a file that has been deleted  
**C**: a file that has been changed