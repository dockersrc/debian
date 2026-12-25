## 👋 Welcome to debian 🚀  

debian base image, published as `casjaysdev/debian`.
It ships no services of its own; use it directly or as a `FROM` base.  
  
  
## Install my system scripts  

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts  
```
  
## Automatic install/update  
  
```shell
dockermgr update os debian
```
  
## Install and run container
  
```shell
mkdir -p "/srv/root/docker/casjaysdev/debian/latest"
git clone "https://github.com/dockermgr/debian" "$HOME/.local/share/CasjaysDev/dockermgr/debian"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/debian/rootfs/." "/srv/root/docker/casjaysdev/debian/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-debian-latest \
--hostname debian \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/srv/root/docker/casjaysdev/debian/latest/data:/data:z" \
-v "/srv/root/docker/casjaysdev/debian/latest/config:/config:z" \
casjaysdev/debian:latest
```
  
## via docker-compose  
  
```yaml
version: "2"
services:
  ProjectName:
    image: casjaysdev/debian
    container_name: casjaysdev-debian-latest
    environment:
      - TZ=America/New_York
      - HOSTNAME=debian
    volumes:
      - "/srv/root/docker/casjaysdev/debian/latest/data:/data:z"
      - "/srv/root/docker/casjaysdev/debian/latest/config:/config:z"
    restart: always
```

## Tags

Images are built for `linux/amd64` and `linux/arm64`.

| Tag | Dockerfile | Built from |
|-----|------------|------------|
| `latest` | `Dockerfile` | `debian:latest` |
| `10` | `Dockerfile.10` | `debian:buster` |
| `11` | `Dockerfile.11` | `debian:bullseye` |
| `12` | `Dockerfile.12` | `debian:bookworm` |
| `13` | `Dockerfile.13` | `debian:trixie` |

The default build also pushes a year-month tag (`yymm`) with `latest`.

- CI publishes the release numbers above. A local `buildx` run uses
  the codenames (`buster`, `bullseye`, `bookworm`, `trixie`) from
  `.env.scripts.*` as tags.

## Commands

| Command | Result |
|---------|--------|
| none | runs any `init.d` service scripts, then stays running |
| any program, e.g. `bash -c '...'` | replaces the entrypoint; its exit status is the container's |
| `shell [args]` | login shell, or `sh` with the given arguments |
| `exec <cmd>` | runs the command |
| `init` | prepares the container and exits |
| `healthcheck` | runs the health check |

## Supported environment variables

Pass these with `docker run -e` or compose `environment`. Files in
`/config/env/*.sh` are read afterwards and override them.

| Variable | Default | Effect |
|----------|---------|--------|
| `TZ` | `America/New_York` | time zone, applied on first start |
| `LANG` | `en_US.UTF-8` | locale; `LC_ALL` follows it |
| `ENTRYPOINT_MESSAGE` | `yes` | `no` silences the startup lines |
| `DEBUGGER` | unset | `on` enables script tracing |
| `DEBUGGER_OPTIONS` | unset | extra `set` flags when debugging |
| `HEALTH_ENABLED` | `yes` | any other value makes the health check pass without checking |
| `CUSTOM_DNS` | unset | `yes` keeps the container's `/etc/resolv.conf`; otherwise it is replaced on first start |
| `EMAIL_RELAY` | unset | mail relay as `host[:port]` (else `172.17.0.1:25`), written to `/config/postfix/main.cf` if that file is absent, which starts postfix |

Set the host name with `--hostname`; an `-e HOSTNAME` value is
overwritten.

The image also sets `TERM`, `PATH`, `SHELL`, `USER`, `CONTAINER_NAME`,
`WWW_ROOT_DIR` and `DISTRO_VERSION` (the image version, such as
`latest`).

Executables placed in `/config/bin` or `/data/bin` are linked into
`/usr/local/bin` on first start. A derived image can set its own
defaults in `/usr/local/etc/docker/functions/*.sh` with
`export VAR="${VAR:-value}"`.

## Build arguments

| Argument | Purpose |
|----------|---------|
| `PULL_URL`, `DISTRO_VERSION` | base image and tag |
| `PACK_LIST` | packages installed at build time |
| `TIMEZONE`, `LANGUAGE` | default time zone and locale |

## Get source files  
  
```shell
dockermgr download src os debian
```
  
## Build container  
  
```shell
git clone "https://github.com/dockersrc/debian" "$HOME/Projects/github/dockersrc/debian"
cd "$HOME/Projects/github/dockersrc/debian" && buildx all 
```
  
## Authors  
  
🤖 casjay: [Github](https://github.com/casjay) 🤖  
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
