Welcome to the containerised-fabric-clis wiki!

Build...

```
docker build -t fabcli .
```

Look around...

```
docker run --rm -it --entrypoint=/bin/sh fabcli
```

Run a command...

```
docker run --rm -i --entrypoint=/usr/local/bin/discover fabcli
```
