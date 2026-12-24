# MagicBox Technology Stack

Versions are those pinned in the repository on 2026-10-28. Change them only
together with `make check` and `make test-container`.

## Controller (operator workstation)

| Component | Version | Pinned in | Rationale |
|-----------|---------|-----------|-----------|
| uv | 0.13.x or newer (tested 0.13.5) | installed by the operator | Fast, lockfile-based Python environment and dependency manager (ADR-0001) |
| Python | 3.14 (`>=3.12,<3.15` allowed) | `.python-version`, `pyproject.toml` | Supported controller Python for ansible-core 2.21 |
| .venv | project-local, created by `uv sync --locked` | `uv.lock` | Isolates tooling from system Python; reproducible |
| ansible-core | 2.21.5 | `pyproject.toml`, `uv.lock` | Current stable Ansible engine; controller Python 3.12-3.14 |
| ansible-lint | 26.10.1 | `pyproject.toml` (`dev` group) | Lints playbooks and roles (production profile) |
| yamllint | 1.38.0 | `pyproject.toml` (`dev` group) | YAML style and syntax |
| markdown | 3.11.2 | `pyproject.toml` (`docs` group) | Markdown to HTML for manuals (ADR-0007) |
| fpdf2 | 2.8.9 | `pyproject.toml` (`docs` group) | Pure-Python PDF generation, no system libraries (ADR-0007) |
| Docker (Desktop/Engine) | any recent | optional | Only for `make test-container` |
| GNU make | system | - | Entry points in `Makefile` |

## Ansible collections

| Collection | Version | Used for |
|------------|---------|----------|
| community.general | 13.5.0 | `community.general.ufw` |
| community.docker | 5.4.0 | `docker_container`, `docker_volume`, docker connection plugin for tests |
| community.crypto | 3.5.1 | Local CA, keys, CSRs, certificates, certificate info |

Pinned in `requirements.yml`, installed into `.ansible/collections`.

## Target (MagicBox)

| Component | Version | Source | Rationale |
|-----------|---------|--------|-----------|
| Hardware | GMKtec Intel Mini PC, `x86_64` | - | Low-power always-on host |
| OS | Ubuntu Server 24.04/26.04 LTS or Debian 12/13 (Ubuntu 24.04 recommended) | OS installer | Docker CE support, LTS lifecycle (ADR-0002) |
| Python 3 | distribution default (3.11-3.14) | OS | Required by Ansible modules |
| python3-requests, python3-cryptography, python3-debian | distribution | apt | Needed by community.docker, community.crypto and `deb822_repository` |
| Avahi (avahi-daemon, avahi-utils, libnss-mdns) | distribution | apt (avahi-daemon first installed by hand) | mDNS responder for `magicbox.local`; MagicBox has a dynamic IP (ADR-0003) |
| ufw | distribution | apt | Host firewall (ADR-0004) |
| Docker Engine (docker-ce, cli, containerd.io, buildx, compose plugins) | 29.x (apt-pinned major) | download.docker.com, key fingerprint verified | Official, current engine (ADR-0002) |
| Portainer CE | 2.45.3 (LTS) | `portainer/portainer-ce:2.45.3` | Web UI for Docker management; LTS channel for stability |

## Default stacks

Deployed as Portainer stacks in the `homelab` environment by `make deploy`
(`playbooks/site.yml`, ADR-0010, ADR-0011, ADR-0021), like every stack below.
Image tags were checked on Docker Hub on 2026-10-28.

| Stack | Image | Port (LAN) | Rationale |
|-------|-------|------------|-----------|
| rabbitmq | `rabbitmq:4.3.7-management` | 5672 AMQP, 15672 UI (HTTP, `/rabbitmq/`) | Current 4.x with management plugin |
| postgresql | `postgres:18.6` | 5432 | Newest major, supported until 2030-11-14 ("LTS" choice) |
| ollama | `ollama/ollama:0.40.12` | 11434 (HTTP, no auth) | Local LLM runtime, CPU inference |
| open-webui (stack `ollama`) | `ghcr.io/open-webui/open-webui:v0.12.5-slim` | 8444 (HTTPS, MagicBox CA) | Chat UI for Ollama; slim: no local RAG (ADR-0019) |
| observability | `grafana/grafana:13.2.5` | 3000 (HTTPS, MagicBox CA, `/grafana/`) | Dashboards and log exploration |
| observability | `grafana/loki:3.7.9` | internal only | Log store (filesystem, TSDB v13) |
| observability | `grafana/alloy:v1.21.2` | internal only | Log collector; replaces Promtail, EOL 2026-03-02 (ADR-0013) |

## CI/CD stack

Deployed as the Portainer stack `jenkins` (ADR-0014). Images are built on
MagicBox from pinned bases (checked 2026-10-29).

| Component | Base / version | Port (LAN) | Rationale |
|-----------|----------------|------------|-----------|
| Jenkins controller | `jenkins/jenkins:2.580.2-lts-jdk21` + pinned plugins | 8443 (HTTPS, MagicBox CA, `/jenkins/`) | Mature CI server that polls GitHub (no inbound webhooks) |
| Jenkins agent | `jenkins/ssh-agent:9.3.1-jdk21` + `docker:29.9.2-cli` + uv 0.13.6 | internal only | Runs builds; uses the host Docker engine |

## API gateway stack

Deployed as the Portainer stack `kong` (ADR-0015). Image tag checked on
Docker Hub on 2026-10-29.

| Component | Image | Port (LAN) | Rationale |
|-----------|-------|------------|-----------|
| Kong Gateway OSS (DB-less) | `kong:3.9.4` | 80 (redirect), 443 (HTTPS, MagicBox CA), host networking | Single entry point `https://magicbox.local/<service>/`; API key for Ollama |

## Object storage stack

Deployed as the Portainer stack `rustfs` (ADR-0018). Version checked on
GitHub releases on 2026-10-30.

| Component | Image | Port (LAN) | Rationale |
|-----------|-------|------------|-----------|
| RustFS | `rustfs/rustfs:1.0.4` | 9100 (S3 API, HTTPS), 9101 (console, HTTPS, `/rustfs/console/`) | S3-compatible buckets with a web console; Apache-2.0, single container, low RAM (MinIO excluded) |

## Docker registry stack

Deployed as the Portainer stack `registry` (ADR-0020). Tags checked on
Docker Hub on 2026-11-04.

| Component | Image | Port (LAN) | Rationale |
|-----------|-------|------------|-----------|
| Docker registry (CNCF Distribution) | `registry:3.1.2` | 5000 (HTTPS, MagicBox CA, htpasswd login) | Private images on the LAN for the apps; single container |
| Registry UI | `joxit/docker-registry-ui:2.6.0` | `127.0.0.1:5001`, through Kong at `/registry/` | Browse images and tags, delete tags; static nginx app, proxies `/v2` to the registry |
| htpasswd (helper, not a service) | `httpd:2.4.69-alpine` | none (`--network none`, removed after use) | bcrypt hash and check of the registry password |

## Scheduler stack

Deployed as the Portainer stack `dkron` (ADR-0022). Tag checked on Docker
Hub on 2026-11-04.

| Component | Image | Port | Rationale |
|-----------|-------|------|-----------|
| Dkron (one server node) | `dkron/dkron:4.2.1` | `127.0.0.1:8090` (host networking), through Kong at `/dkron/` with basic-auth | Cron for the services with UI, API, history; HTTP, shell, RabbitMQ executors |

## OpenBot server (host, not a stack)

Role `openbot` (ADR-0026). Release checked on GitHub on 2026-12-24.

| Component | Version | Port | Rationale |
|-----------|---------|------|-----------|
| OpenBot self-hosted server | `0.95.0` first install (`openbot_version`, SHA-256 pinned); then the vendor updater | none (outbound only; control socket `/run/openbot/control.sock`) | Coding and computer-use agents on MagicBox, used from `https://openbot.run/app` |

Paths: `/opt/OpenBot/` (app, hosted scripts), `/usr/local/bin/openbot`,
`/var/lib/openbot/` (service user data), `/etc/systemd/system/openbot*`,
`/etc/apparmor.d/openbot-hosted`, `/opt/github-projects/`,
`/etc/sudoers.d/openbot` (when `openbot_passwordless_sudo`).

## Apps (inventory/group_vars/magicbox/apps.yml, git-ignored)

Deployed by their own Jenkins pipelines (jobs created by `make deploy` with
Job DSL) as Portainer stacks; routed by Kong (ADR-0016, ADR-0017).

| App | Image | Port | URL |
|-----|-------|------|-----|
| tester-app | `magicbox.local:5000/tester-app:<commit>` (built on MagicBox, pushed to the registry, `python:3.15.2-slim-trixie`) | `127.0.0.1:18001` -> 3000 (port from the registry) | `https://magicbox.local/tester-app` |

## Runtime layout on MagicBox

| Path / object | Purpose |
|---------------|---------|
| `portainer_data` (Docker volume) | Portainer database and settings (persistent) |
| `/opt/magicbox/portainer/certs/` | `ca.key`, `ca.crt`, `portainer.key`, `portainer.csr`, `portainer.crt` |
| `/opt/magicbox/portainer/secrets/admin_password` | Bootstrap admin password (root 0600) |
| `/etc/docker/daemon.json` | Log rotation, live-restore |
| `/etc/apt/preferences.d/docker-ce.pref` | Docker major-version pin |
| `/etc/avahi/avahi-daemon.conf` | mDNS publishing on the LAN interface |
| `/etc/systemd/resolved.conf.d/magicbox-mdns.conf` | Disables resolved's mDNS/LLMNR |
| `/etc/ufw/after.rules` (MAGICBOX DOCKER-USER block) | Limits Docker-published ports to the LAN (ADR-0012) |
| `/opt/magicbox/stacks/observability/` | Loki and Alloy configs, Grafana data source, Grafana TLS copy |
| `/opt/magicbox/stacks/rabbitmq/magicbox.conf` | RabbitMQ management path prefix |
| `/opt/magicbox/apps/apps.json` | App name -> host port, written by `make deploy`, read by the app pipelines |
| `/opt/magicbox/stacks/jenkins/casc/apps.yaml` | Job DSL definitions of the app jobs (JCasC), written by `make deploy` |
| `/opt/magicbox/stacks/kong/` | Kong declarative config (with the API key, root 0400), TLS copy |
| `/opt/magicbox/stacks/rustfs/tls/` | RustFS TLS copy (UID 10001, 0400) |
| `/opt/magicbox/stacks/registry/` | Registry TLS copy, `auth/htpasswd` (bcrypt, root 0400) |
| `/etc/docker/certs.d/magicbox.local:5000/ca.crt` | MagicBox CA trusted by the local Docker engine for the registry |
| `/opt/magicbox/stacks/ollama/tls/` | Open WebUI TLS copy (root 0400) |
| Volumes `rabbitmq_data`, `postgresql_data`, `ollama_data`, `open_webui_data`, `loki_data`, `alloy_data`, `grafana_data`, `rustfs_data`, `registry_data`, `dkron_data`, `jenkins_home` | Stack data (persistent) |

## Network

| Port | Protocol | Service | Allowed from |
|------|----------|---------|--------------|
| 22 | TCP | SSH | `magicbox_lan_cidr` |
| 9443 | TCP | Portainer HTTPS | `magicbox_lan_cidr` |
| 5353 | UDP | mDNS (Avahi) | `magicbox_lan_cidr` |
| 80, 443 | TCP | Kong API gateway (HTTP redirect, HTTPS) | `magicbox_lan_cidr` (ufw) |
| 3000 | TCP | Grafana HTTPS | `magicbox_lan_cidr` (DOCKER-USER) |
| 5672, 15672 | TCP | RabbitMQ AMQP, management UI | `magicbox_lan_cidr` (DOCKER-USER) |
| 5432 | TCP | PostgreSQL | `magicbox_lan_cidr` (DOCKER-USER) |
| 11434 | TCP | Ollama API | `magicbox_lan_cidr` (DOCKER-USER) |
| 8444 | TCP | Open WebUI (HTTPS) | `magicbox_lan_cidr` (DOCKER-USER) |
| 9100, 9101 | TCP | RustFS S3 API, console (HTTPS) | `magicbox_lan_cidr` (DOCKER-USER) |
| 5000 | TCP | Docker registry (HTTPS) | `magicbox_lan_cidr` (DOCKER-USER) |
| 9000 | TCP | Portainer HTTP | disabled (`--http-disabled`) |
| 8000 | TCP | Portainer Edge tunnel | blocked (unused) |
| 2375/2376 | TCP | Docker API | never enabled |
