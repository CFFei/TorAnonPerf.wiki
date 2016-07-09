## Shadow-tor experiment setup

### docker naive ubuntu

```bash
apt install docker.io
/etc/init.d/docker start
```

### shadow-plugin-tor

```bash
gunzip -c shadow-tor.tar.gz | docker load
docker run -t -i -u shadow shadow-tor /bin/bash
cd home/shadow/shadow-plugin-tor/resource
tar xaf shadowtor-500r-1800c-config.tar.xz
mv shadowtor-500r-1800c-config shadowtor-500r-1800c
cd shadowtor-500r-1800c
shadow-tor -i shadow.config.xml
```

### shadow-tor network setup

> `generate.py`
