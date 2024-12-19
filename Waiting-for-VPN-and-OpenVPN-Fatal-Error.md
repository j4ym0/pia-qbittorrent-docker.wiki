# Stuck on Waiting for VPN to connect
This is usually when OpenVPN is unable to create the tunnel device or the tunnel device drive is not loaded in the host kernel.
Since v5.0.3 more information is displayed in the container logs e.g. `ERROR: Cannot open TUN/TAP dev /dev/net/tun: Operation not permitted (errno=1)`

First check you have added `--cap-add=NET_ADMIN` when creating the container as this is required in docker for most VPNs.

### Cannot open TUN/TAP dev
You can use the below script and run it on the host system to create and load the tunnel driver or add `--device=/dev/net/tun` when creating the container.

```sh
#!/bin/sh

# Create the necessary file structure for /dev/net/tun
if ( [ ! -c /dev/net/tun ] ); then
  if ( [ ! -d /dev/net ] ); then
    mkdir -m 755 /dev/net
  fi
  mknod /dev/net/tun c 10 200
  chmod 0755 /dev/net/tun
fi

# Load the tun module if not already loaded
if ( !(lsmod | grep -q "^tun\s") ); then
  insmod /lib/modules/tun.ko
fi
```
[source](https://www.synoforum.com/threads/device-dev-net-tun-not-working-anymore-after-docker-update-18-09-0-0513.3074/post-14157)

# Portainer
Portainer may not fully expose the tun device or driver to the container. Additionally, its web interface might lack options for configuring advanced device or capability settings. To resolve this, use the Docker CLI or docker-compose, ensuring all required options `--device` and `--cap-add` are included. For more details, refer to the [Examples](#Examples).

Some users have experienced issues accessing the Portainer web interface after adding the `--device` option through Portainer itself. It is recommended to use the Docker CLI or docker-compose to configure the `--device` option.

# Examples

## Docker cli

With Cap Admin
```
docker run -d --init --name=pia --restart unless-stopped --cap-add=NET_ADMIN \
-v /My/Downloads/Folder/:/downloads -p 8888:8888 -e REGION="Netherlands" \
-e USER=xxxxxxx -e PASSWORD=xxxxxxxx j4ym0/pia-qbittorrent
```

With tun device
```
docker run -d --init --name=pia --restart unless-stopped --cap-add=NET_ADMIN --device=/dev/net/tun \
-v /My/Downloads/Folder/:/downloads -p 8888:8888 -e REGION="Netherlands" \
-e USER=xxxxxxx -e PASSWORD=xxxxxxxx j4ym0/pia-qbittorrent
```

## Docker Compose

With Cap Admin
```
services:
    pia-qbittorrent:
        image: j4ym0/pia-qbittorrent
        container_name: pia-qbittorrent
        cap_add:
            - NET_ADMIN
        environment:
            - REGION=Netherlands
            - USER=
            - PASSWORD=
        volumes:
            - ./config:/config
            - ./downloads:/downloads
        ports:
            - "8888:8888"
        restart: unless-stopped
```

With tun device
```
services:
    pia-qbittorrent:
        image: j4ym0/pia-qbittorrent
        container_name: pia-qbittorrent
        cap_add:
            - NET_ADMIN
        devices:
            - /dev/net/tun:/dev/net/tun
        environment:
            - REGION=Netherlands
            - USER=
            - PASSWORD=
        volumes:
            - ./config:/config
            - ./downloads:/downloads
        ports:
            - "8888:8888"
        restart: unless-stopped
```
