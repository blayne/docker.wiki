### --net

Example
`sudo docker run --net=host -i -t <container_name>`

`--net=bridge`: (default) Provides a 172.17.x.x address.  
`--net=host`: The container adopts the configuration of the host.  
`--net=container:<container_name>`: The networking configuration of this container works as part of the config of the other container.  
`--net=none`: No network configuration provided. The network can be manually configured.

### --dns

`-h <hostname> or --hostname=<hostname>`: Configures a hostname. Determines what `/etc/hostname` and `/etc/hosts` contain.  
`--dns=<ip_address>`: Sets a DNS server.  
`--dns-search=<domain>`: Sets a DNS search domain.

### Port Forwarding

`-P`: Maps all ports.  
`-p`: Maps specific ports.

Example
```
-p 0.0.0.0:8080:80
-p 192.168.1.5:2222:22
```

### Communication Between Containers

Invoked when the Docker daemon is invoked. Must be configured in `/etc/default/docker`

`--iptables=false|true`

`false`: retricts Docker from making changes to the host's iptables

### Creating a custom network bridge

This will change the IP addresses assigned to containers.

1. Stop Docker  
`sudo service docker stop`

2. Bring the Docker interface down  
`sudo ip link set dev docker0 down`

3. Delete the existing bridge  
`sudo brctl delbr docker0`

4. Create a new bridge  
`sudo brctl addbr bridge0`

5. Give the new bridge an IP address  
`sudo ip addr add 192.168.6.1/24 dev bridge0`

6. Bring the bridge up  
`sudo ip link set dev bridge0 up`

7. Add the bridge to the Docker config

`/etc/default/docker`:
+ DOCKER_OPTS=" -b=bridge0"

#8. Start Docker  
`sudo service docker start`

Now, containers will have IPs in the 192.168.6.1/24 space.