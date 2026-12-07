# Docker-Nagios

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Soutenir-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/sirterrific) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white) [![Last commit](https://img.shields.io/github/last-commit/SirTerrific/Docker-Nagios)](https://github.com/SirTerrific/Docker-Nagios/commits)

Docker image for Nagios

Build Status: [![build-test](https://github.com/SirTerrific/Docker-Nagios/actions/workflows/build.yml/badge.svg)](https://github.com/SirTerrific/Docker-Nagios/actions/workflows/build.yml)

Nagios Core running on Ubuntu 24.04 LTS with NagiosGraph & NRPE

| Product | Version |
| ------- | ------- |
| Nagios Core | 4.5.14 |
| Nagios Plugins | 2.5 |
| NRPE | 4.1.3 |
| NCPA | 3.5.0 |
| NSCA | 2.10.3 |
| NagiosTV | 0.10.0 |

### Building and testing

```sh
docker build -t nagios-fork:4.5.14 .
bash tests/smoke.sh <container> 4.5.14
```

The `build-test` GitHub Actions workflow runs the same build and smoke test on each push and pull request.

### Security

See [SECURITY.md](SECURITY.md) to report a vulnerability. Dependabot proposes weekly updates for the base image and GitHub Actions.

### Configurations
Nagios Configuration lives in /opt/nagios/etc
NagiosGraph configuration lives in /opt/nagiosgraph/etc

### Install

```sh
docker pull ghcr.io/sirterrific/docker-nagios:latest
```

Image tags published on every build of `master`:

| Tag | Meaning |
|-----|---------|
| `latest` | Most recent build (moves) |
| `4.5.14` | Latest build for that Nagios Core version (moves with weekly rebuilds) |
| `4.5.14-YYYYMMDD-<sha7>` | One specific build (never overwritten): pin this one in production |

### Running

Run with the example configuration with the following:

```sh
docker run --name nagios4 -p 0.0.0.0:8080:80 ghcr.io/sirterrific/docker-nagios:latest
```

alternatively you can use external Nagios configuration & log data with the following:

```sh
docker run --name nagios4  \
  -v /path-to-nagios/etc/:/opt/nagios/etc/ \
  -v /path-to-nagios/var:/opt/nagios/var/ \
  -v /path-to-custom-plugins:/opt/Custom-Nagios-Plugins \
  -v /path-to-nagiosgraph-var:/opt/nagiosgraph/var \
  -v /path-to-nagiosgraph-etc:/opt/nagiosgraph/etc \
  -p 0.0.0.0:8080:80 ghcr.io/sirterrific/docker-nagios:latest
```

Note: The path for the custom plugins will be /opt/Custom-Nagios-Plugins, you will need to reference this directory in your configuration scripts.

There are a number of environment variables that you can use to adjust the behaviour of the container:

| Environamne Variable | Description |
|--------|--------|
| MAIL_RELAY_HOST | Set Postfix relayhost |
| MAIL_INET_PROTOCOLS | set the inet_protocols in postfix |
| NAGIOS_FQDN | set the server Fully Qualified Domain Name in postfix |
| NAGIOS_TIMEZONE | set the timezone of the server |

For best results your Nagios image should have access to both IPv4 & IPv6 networks 

#### Troubleshooting: `Failed to create IO broker set: Cannot allocate memory`

Nagios sizes its IO broker from the open-files limit (`nofile`). When the Docker daemon gives containers `nofile=infinity` (about 1 billion), the allocation fails and the container restarts in a loop. Check with `docker run --rm alpine sh -c 'ulimit -n'`, then set a limit:

```sh
docker run --ulimit nofile=65536:65536 ...
```

or in `docker-compose.yml` (already set in the example file):

```yaml
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
```

#### Credentials

The default credentials for the web interface is `nagiosadmin` / `nagios`

### Extra Plugins

* Nagios nrpe [<http://exchange.nagios.org/directory/Addons/Monitoring-Agents/NRPE--2D-Nagios-Remote-Plugin-Executor/details>]
* Nagiosgraph [<http://exchange.nagios.org/directory/Addons/Graphing-and-Trending/nagiosgraph/details>]
* JR-Nagios-Plugins -  custom plugins I've created [<https://github.com/JasonRivers/nagios-plugins>]
* WL-Nagios-Plugins -  custom plugins from William Leibzon [<https://github.com/willixix/WL-NagiosPlugins>]
* JE-Nagios-Plugins -  custom plugins from Justin Ellison [<https://github.com/justintime/nagios-plugins>]
* DF-Nagios-Plugins - custom pluging for MSSQL monitoring from Dan Fruehauf [<https://github.com/danfruehauf/nagios-plugins>]
* check-mqtt - custom plugin for mqtt monitoring from Jan-Piet Mens [<https://github.com/jpmens/check-mqtt.git>]
