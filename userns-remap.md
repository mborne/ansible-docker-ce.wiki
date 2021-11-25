Note that with `{"userns-remap":"pi"}`, and the following setup, "root" user in a container is "pi" on the host :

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

See also [heyfluke/remap_docker_user_to_host_user.md](https://gist.github.com/heyfluke/b8372df866ec2584f9a51ca7d7fe9ebb)


