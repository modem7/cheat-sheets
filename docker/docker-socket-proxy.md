# Docker Socket Proxy
A filtering HTTP proxy between containers and `docker.sock`: each client gets only the parts of the Docker API you switch on. Use it for [Traefik](../apps/traefik.md), dashboards and monitors that would otherwise mount the socket.

Project: [linuxserver/docker-socket-proxy](https://github.com/linuxserver/docker-socket-proxy), [Tecnativa/docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)
Documentation: [LinuxServer.io docs](https://docs.linuxserver.io/images/docker-socket-proxy/), [Docker daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)

## Why Not Mount the Socket
- Access to the Docker API is root on the host: a client can start a privileged container with `/` mounted.
- `:ro` on the socket mount does **not** make the API read-only.
- A compromised web-facing container with the socket is a compromised host.
- The proxy narrows the API by URL path and method. It does not inspect request bodies and has no authentication: anything that can reach port 2375 gets whatever you enabled.

## Images
IMAGE | NOTES
---|---
`lscr.io/linuxserver/socket-proxy` | Used below. Extra read gates (`ALLOW_LOGS` and friends), Podman `LIBPOD_*` variables, runs read-only
`tecnativa/docker-socket-proxy` | The original. Same main variables, but **behaves differently**: see [LinuxServer vs Tecnativa](#linuxserver-vs-tecnativa)

Pin a version tag or digest rather than `latest`. For LinuxServer, use `3.4.9-r0-ls109` or later: older builds lack some of the denials described here.

## Variables
`1` allows, `0` denies. Path prefixes also match with a `/vX.Y` API version in front.

### Methods and Defaults On
VARIABLE | DEFAULT | ALLOWS
---|---|---
`POST` | `0` | Methods other than `GET` and `HEAD` (so also `PUT` and `DELETE`). Grants no path by itself
`EVENTS` | `1` | `/events`
`PING` | `1` | `/_ping`
`VERSION` | `1` | `/version`

### API Sections
All default to `0`. Reading needs only the section; writing needs the section **and** `POST=1`.

VARIABLE | PATH | WITH `POST=1`, RISK
---|---|---
`CONTAINERS` | `/containers` | Create, start, stop, kill, delete, prune. **Root on the host**
`EXEC` | `/exec` | Start an exec session. Creating one is under `/containers`
`IMAGES` | `/images` | Pull, push, tag, load, delete. Reading alone can export whole images
`BUILD` | `/build` | Run arbitrary build steps
`COMMIT` | `/commit` | Make images from containers
`NETWORKS` | `/networks` | Create, delete, connect containers
`VOLUMES` | `/volumes` | Create, delete (data loss)
`SERVICES` | `/services` | Swarm services. Treat as root. Reading includes service logs, whatever `ALLOW_LOGS` says
`SWARM` | `/swarm` | Join, leave, update the swarm. Reading alone returns the join tokens. Leave off
`NODES` / `TASKS` | `/nodes` / `/tasks` | Swarm nodes and tasks. Task logs bypass `ALLOW_LOGS`
`CONFIGS` | `/configs` | Swarm configs
`SECRETS` | `/secrets` | Swarm secrets. Leave off
`PLUGINS` | `/plugins` | Install plugins on the host. Treat as root
`AUTH` | `/auth` | Registry credential check. Leave off
`INFO` | `/info` | Host and daemon details
`SYSTEM` | `/system` | Disk usage
`DISTRIBUTION` | `/distribution` | Registry image information
`SESSION` | `/session` | BuildKit session
`GRPC` | `/grpc` | BuildKit gRPC (listed by Tecnativa only)

### Container Actions
All default to `0`.

VARIABLE | PATH UNDER `/containers/{id}/` | IMAGE
---|---|---
`ALLOW_START` | `start` | Both
`ALLOW_STOP` | `stop` | Both
`ALLOW_RESTARTS` | `stop`, `restart`, `kill` | Both
`ALLOW_PAUSE` / `ALLOW_UNPAUSE` | `pause` / `unpause` | Both
`ALLOW_LOGS` | `logs` | LinuxServer
`ALLOW_TOP` | `top` | LinuxServer
`ALLOW_CHANGES` | `changes` | LinuxServer
`ALLOW_EXPORT` | `export` (whole filesystem) | LinuxServer
`ALLOW_ARCHIVE` | `archive` (copy files out; in with `POST=1`) | LinuxServer

- LinuxServer: `ALLOW_START`, `ALLOW_STOP`, `ALLOW_RESTARTS`, `ALLOW_PAUSE` and `ALLOW_UNPAUSE` work with `POST=0` and without `CONTAINERS`.
- LinuxServer: `ALLOW_LOGS`, `ALLOW_TOP`, `ALLOW_CHANGES`, `ALLOW_EXPORT` and `ALLOW_ARCHIVE` also need `CONTAINERS=1`.

### Other Settings
VARIABLE | DEFAULT | DESCRIPTION
---|---|---
`LOG_LEVEL` | `info` | `debug`, `info`, `notice`, `warning`, `err`, `crit`, `alert`, `emerg`
`SOCKET_PATH` | `/var/run/docker.sock` | Socket path inside the proxy
`DISABLE_IPV6` | `0` | `1` stops the IPv6 bind
`TIMEOUT_CLIENT` / `TIMEOUT_SERVER` | `10` | LinuxServer only, in minutes
`LIBPOD_*` | `0` (`LIBPOD_PING`, `LIBPOD_VERSION`: `1`) | LinuxServer only: Podman `/libpod/` paths, see its README

## What POST Really Permits
`POST=1` is global: it opens writes on **every** enabled section.

With `CONTAINERS=1` and `POST=1` | LINUXSERVER | TECNATIVA
---|---|---
Create, start, stop, kill, delete containers | Allowed, even with `ALLOW_START=0` and `ALLOW_STOP=0` | Allowed, even with `ALLOW_START=0` and `ALLOW_STOP=0`
Create an exec session | Needs `EXEC=1` | Allowed with `EXEC=0`
Start an exec session | Needs `EXEC=1` | Needs `EXEC=1`
Write files into a container | Needs `ALLOW_ARCHIVE=1` | Allowed
Pause | Needs `ALLOW_PAUSE=1` | Allowed

`EXEC=0` does not make `CONTAINERS=1` plus `POST=1` safe: a client can still create and start a privileged container. To only restart things, leave `POST=0` (LinuxServer) and use `ALLOW_RESTARTS=1`.

## LinuxServer vs Tecnativa
BEHAVIOUR | LINUXSERVER | TECNATIVA
---|---|---
`ALLOW_START` / `STOP` / `RESTARTS` / `PAUSE` / `UNPAUSE` | Work with `POST=0` | Need `POST=1`
`CONTAINERS=1`, `POST=0`: logs, top, changes, export, archive download | Denied until the matching `ALLOW_*` | **Allowed**
`CONTAINERS=1`, `POST=0`: `GET .../attach/ws` (can write to stdin) | Denied | **Allowed**
`/libpod/` paths | Separate `LIBPOD_*` variables (the plain `ALLOW_*` apply too) | Covered by the plain variables

## Compose Example
Traefik reaches the proxy over an `internal` network. The proxy publishes no port and has no route out.

```yaml
services:
  socket-proxy:
    image: lscr.io/linuxserver/socket-proxy:latest   # pin a version
    restart: unless-stopped
    environment:
      CONTAINERS: 1          # all Traefik needs beyond the defaults
      POST: 0
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    read_only: true
    tmpfs:
      - /run
    networks: [socket]

  traefik:
    image: traefik:v3
    restart: unless-stopped
    command:
      - --providers.docker.endpoint=tcp://socket-proxy:2375
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
    ports:
      - "80:80"
    depends_on: [socket-proxy]
    networks: [socket, web]

networks:
  socket:
    name: socket-proxy-net
    internal: true
  web:
```

- Never publish 2375 (`ports:`) and never put it on a shared reverse proxy network.
- One proxy per client keeps one client's permissions from reaching another.

## Pointing Clients at It
CLIENT | SETTING
---|---
Traefik (`traefik.yml`) | `providers.docker.endpoint: tcp://socket-proxy:2375`, with `CONTAINERS=1`
Docker CLI and most tools | `DOCKER_HOST=tcp://socket-proxy:2375`

Remove the client's own `docker.sock` mount, or the proxy changes nothing. `CONTAINERS=1` still lets the client inspect every container, **including its environment variables**.

## Test What Is Allowed
Run curl on the proxy's network. `403` means the proxy refused; `404` for a container that does not exist means the request got through to Docker.

```bash
p() { docker run --rm --network socket-proxy-net curlimages/curl -s -o /dev/null -w '%{http_code}\n' "$@"; }

p 'http://socket-proxy:2375/version'                             # 200
p 'http://socket-proxy:2375/containers/json'                     # 200 with CONTAINERS=1
p 'http://socket-proxy:2375/images/json'                         # 403
p 'http://socket-proxy:2375/containers/NO_SUCH/logs?stdout=1'    # 403
p -X POST 'http://socket-proxy:2375/containers/NO_SUCH/stop'     # 403
```

Expected codes are for the Compose example above.

Test writes only as `/containers/NO_SUCH/<ACTION>`, so an allowed request changes nothing. Never test `create` or `prune`: they take no name, and `prune` deletes every stopped container.

## Troubleshooting
SYMPTOM | FIX
---|---
`403 Forbidden`, `Request forbidden by administrative rules` | Find the method and path in `docker logs <PROXY>`, then enable that section
403 on a `POST` or `DELETE` although the section is `1` | `POST=0`. Read [What POST Really Permits](#what-post-really-permits) before changing it
403 on `ALLOW_START` and friends with Tecnativa | It also needs `POST=1`
403 on `logs` with LinuxServer | Set `ALLOW_LOGS=1` as well as `CONTAINERS=1`
403 on exec with LinuxServer | Needs `CONTAINERS=1`, `EXEC=1` and `POST=1`
`503 Service Unavailable` | Proxy cannot reach the socket: check the mount, `SOCKET_PATH` and proxy logs. SELinux hosts may block it (`--security-opt label=disable`, which drops SELinux labelling for that container)
Client cannot resolve `socket-proxy` | Both services must share a network
Long-running stream drops when idle | Raise `TIMEOUT_CLIENT` and `TIMEOUT_SERVER` (LinuxServer)
Proxy will not start with `read_only: true` | LinuxServer: add `tmpfs: [/run]`. Tecnativa needs a writable `/tmp`

## See Also
- [Docker](docker.md)
- [Docker-Compose](docker-compose.md)
- [Docker Networking](docker-networking.md)
- [Traefik](../apps/traefik.md)
- [Security](../security/security.md)
