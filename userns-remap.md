Note that it is possible to map "root" in docker to local user (ex : "pi") with the following config :

* `/etc/subuid` : 

```
mickael:1000:1
mickael:100000:65536
```

* `/etc/subgid` : 

```
pi:1000:1
pi:100000:65536
```
