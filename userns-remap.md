Note that it is possible to customize uid and gid :

* `/etc/subuid` : 

```
pi:1000:1
pi:100000:65536
```

* `/etc/subgid` : 

```
pi:1000:1
pi:100000:65536
```

With this setup and `{"userns-remap":"pi"}`, "root" user in a container is "pi" on the host
