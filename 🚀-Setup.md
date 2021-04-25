## Requirements and Preparation

First of all, you need Docker to be installed on the host system. If you want to use the `Memory` and `MemorySwap` limitations, you may need to take some steps to enable it.

First, check if the swap limit support is enabled. To do so, use the following command.
```
$ docker info
```
If you see the following warning ...
```
WARNING: No swap limit support
```
... open the grub config file (`/etc/default/grub`) and add the following to the `GRUB_CMDLINE_LINU` variable.
```
cgroup_enable=memory swapaccount=1
```
After that, execute the following command as root and restart the server.
```
$ sudo update-grub
```

Also, you may want to install docker-compose, if you want to use it for the setup.
```
$ sudo apt install -y docker-compose
```

Now, you have three options to set up ranna.

# A) Via docker-compose *(recommended)*

Simply take this [`docker-compose.yml`](https://github.com/zekroTJA/ranna/blob/master/docker-compose.yml).
```
$ curl -Lo docker-compose.yml https://raw.githubusercontent.com/zekroTJA/ranna/master/docker-compose.yml
```
It contains the service definitions for ranna as well as for traefik, which is used as edge server. As example, there is also a [rate limit](https://doc.traefik.io/traefik/middlewares/ratelimit/) middleware defined. You can also add an [authorization middleware](https://doc.traefik.io/traefik/middlewares/basicauth/), if you want to give access only to certain people/services.

To start up the stack, just execute the following command.
```
$ docker-compose up -d
```