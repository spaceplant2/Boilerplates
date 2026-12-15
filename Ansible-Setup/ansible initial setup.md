---
aliases:
properties: []
tags:
  - - object Promise
---
# Chronos Configuration

This guide documents a working setup of Ansible with an ARA API server running via Docker Compose, on Debian 13, along with a set of Ansible analysis and security tools.

## Overview

The setup uses two isolated pieces:

- **ARA API server** runs in the official Docker container, managed with Docker Compose, publishing port `8100` on the host (mapped to the container's internal `8000`).
- **Ansible + ARA client** live in a dedicated Python virtual environment at `~/services/ara`, and communicate with the server over HTTP.
- Additional tools to assist with inventory files and variables: **[ansible-roster](https://gitlab.com/jlecomte/ansible/ansible-roster)**, **[ansible-playbook-grapher](https://github.com/haidaraM/ansible-playbook-grapher)**, **[ansible-inventory-grapher](https://github.com/willthames/ansible-inventory-grapher)**.
- Additional tools to assist with playbook creation: **[ansible-static-lint](https://github.com/arhuman/ansible-static-lint)**, **[ansible-lint](https://github.com/ansible/ansible-lint)**, and [TD4A](https://github.com/cidrblock/td4a).
- Additional tools to assist with security: **[KICS](https://github.com/Checkmarx/kics)** and **[ansible-security-scanner](https://github.com/cpeoples/ansible-security-scanner)**

Keeping the client in a venv avoids Debian 13's PEP 668 restriction (`externally-managed-environment`) and guarantees Ansible and the ARA callback plugin share the same Python interpreter - a requirement for the callback to be loaded.
## Prerequisites

Install the Python venv tooling (Debian 13 does not include it by default), Docker, and the Compose plugin:

```bash
sudo apt update
sudo apt install -y python3-venv python3-full docker.io docker-compose-v2 graphviz
```

`graphviz` is required by both graphing tools. Also ensure your user can run Docker without `sudo` (log out and back in afterwards):

```bash
sudo usermod -aG docker "$USER"
```
## Step 1 - Create directories

Create a persistent directory for the server's configuration and database, and a location for the client venv:

```bash
mkdir -p ~/services/ara/server
```
## Step 2 - Create the Docker Compose file for ARA

Create `~/services/ara/docker-compose.yml`:

```yaml
---
services:
  ara-api:
    image: docker.io/recordsansible/ara-api:latest
    container_name: ara-api
    restart: unless-stopped
    tty: true
    ports:
      - "8100:8000"
    volumes:
      - ~/services/ara/server:/opt/ara
```

Start the server:

```bash
cd ~/services/ara
docker compose up -d
```

Verify it is running:

```bash
docker compose ps
docker compose logs ara-api
```

On first start the container creates `settings.yaml` and `ansible.sqlite` inside `~/services/ara/server`.

## Step 3 - Configure `ALLOWED_HOSTS`

ARA follows Django's `ALLOWED_HOSTS` rules. It accepts exact hostnames/IPs, subdomain wildcards, and the global `"*"`. It does **not** accept IP ranges or partial wildcards.

Edit the settings file and change the allowed hosts, then restart the container so the new settings take effect:

```yaml
ALLOWED_HOSTS:
  - "*"
```

## Step 4 - Create the client virtual environment

```bash
python3 -m venv ~/services/ara
source ~/services/ara/bin/activate
pip install --upgrade pip
```

Install Ansible, ARA client, and the Python-based analysis tools in a single pip command:

```bash
pip install ansible ara ansible-inventory-grapher ansible-lint ansible-playbook-grapher ansible-security-scanner ansible-vars ansible-static-lint
```

Notes on individual tools:
- `ansible-playbook-grapher` recommends running in a virtual environment to avoid ansible-core version conflicts.
- `ansible-security-scanner` requires Python 3.11+.
- `ansible-static-lint` ships a static binary inside its wheel, so `pip install` works in a venv and starts no Python interpreter at runtime.[](https://pypi.org/project/ansible-static-lint/0.7.0/#1)[](https://github.com/arhuman/ansible-static-lint#1)

Confirm everything resolves inside the venv:

```bash
which python3   # should be ~/services/ara/bin/python3
which ansible
which ara
which astl
```
## Step 5 - Install `ansible-roster` via Ansible Galaxy

`ansible-roster` is an Ansible inventory plugin and is installed as a Galaxy collection, followed by its Python dependencies:

```bash
ansible-galaxy collection install -U julien_lecomte.roster
pip install boltons cerberus exrex
```
## Step 6 - Create Docker Apps
### Step 6a - Create the Docker Compose file for KICS

KICS officially deprecated GitHub release binaries and recommends the Docker image. Create `~/services/kics/kics-compose.yml`:

```yaml
---
services:
  kics:
    image: checkmarx/kics:latest
    container_name: kics
    volumes:
      - ./playbooks:/path
    command: scan -p /path --output-path /path/results
```

Adjust the volume path and command flags as needed. Note that KICS is designed to build, run a scan, then shut down. It will leave the scan results behind in the configured location. Using a docker-compose file makes automation a bit easier as cron jobs or SystemD timers can point at this instead of adding long commands with configuration specifics in them.

### Step 6b - Create Docker Compose for TD4A

```yaml
---
services:
	td4a:
		image: cidrblock/td4a
		container_name: td4a
		ports:
			- 5000:5000
```

### Step 6c - Semaphore UI (optional appliance)

Semaphore UI can be deployed alongside ARA as a web-based playbook runner. Create `~/services/semaphore/semaphore-compose.yml`:

```yaml
services:
  semaphore:
    image: semaphoreui/semaphore:latest
    container_name: semaphore
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_PASSWORD: changeme
      SEMAPHORE_ADMIN_NAME: "Admin"
      SEMAPHORE_ADMIN_EMAIL: admin@localhost
    volumes:
      - ./data:/var/lib/semaphore
volumes:
  semaphore-data:
```

Access the UI at `http://<hostname>:3000` and log in as `admin` / `changeme`. The `/api/ping` endpoint can be used for health verification.
## Step 7 - Configure the client

Each time you open a new shell you need to activate the venv and set these variables, or add these lines to `~/.bashrc` for permanence:

```bash
source ~/services/ara/bin/activate
export ANSIBLE_CALLBACK_PLUGINS="$(python3 -m ara.setup.callback_plugins)"
export ARA_API_CLIENT="http"
export ARA_API_SERVER="http://127.0.0.1:8100"
```

`ANSIBLE_CALLBACK_PLUGINS` must be evaluated with the venv's `python3` - using the system interpreter will fail with `ModuleNotFoundError: No module named 'ara.setup'` because ARA is not installed there.

## Step 8 - Test

Run the test playbook from your playbook directory:

```bash
ansible-playbook playbooks/test/test.yml
```

Then verify the data reached the server:

```bash
ara playbook list
ara host list
```

You can also browse the web UI at `http://<hostname>:8100`.

## Verification

```bash
# Ansible
ansible --version
# ARA
ara --version
ara playbook list
# Semaphore (after deploying the compose file below)
curl -s http://localhost:3000/api/ping
# pip-installed tools
ansible-inventory-grapher --version
ansible-lint --version
ansible-playbook-grapher --version
ansible-security-scanner --version
ansible-vars --version
astl --version
# Galaxy plugin
ansible-galaxy collection list | grep roster
# KICS (Docker)
docker compose -f kics-compose.yml run --rm kics version
```

## Troubleshooting

**`ModuleNotFoundError: No module named 'ara.setup'`**  
The venv is not active, or `python3` is resolving to `/usr/bin/python3`. Run `source ~/services/ara/bin/activate` and re-check with `which python3`.

**`400 Bad Request` from the server**  
The `Host` header of the request is not in `ALLOWED_HOSTS`. Ensure `"*"` is present in `~/services/ara/server/settings.yaml`, then run `docker compose restart ara-api`. Check `docker compose logs ara-api` for the disallowed host value.[](https://github.com/ansible-community/ara/blob/e10f5860e270e044d856246ed02779b44fa207e9/doc/source/troubleshooting.rst)

**`Connection refused`**  
The container is not running, or `ARA_API_SERVER` points at the wrong port. Confirm with `docker compose ps` and ensure the URL matches the published port (`8100` in this setup).

**Data does not appear after running a playbook**  
`ANSIBLE_CALLBACK_PLUGINS` is unset or was evaluated with the wrong interpreter. Echo it to confirm it points inside the venv's `site-packages/ara/plugins/callback`.

## Notes on maintainability

- The container's state lives entirely in `~/services/ara/server`, so it can be backed up or migrated by copying that directory.
- The client venv is self-contained and can be deleted and rebuilt without affecting the system Python.
- Server upgrades: `docker compose pull`, then `docker compose up -d` from `~/services/ara` - the volume preserves data and settings.
