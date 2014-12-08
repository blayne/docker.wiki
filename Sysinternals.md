Docker sysinternal files live in `/var/lib/docker`.
* different on CoreOS

`repositories-aufs`: a json file of the repositories. To view, use `cat <filename> | python -n json.tool`.  
`containers`: files associated with individual containers including `hostname`, `hosts`, and `resolv.conf`  
`/aufs/diff`: difference between image snapshots