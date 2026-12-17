
[Ansible initial setup](Ansible_initial_setup.md)

TD4A (Template Designer for Automation) is a **web-based visual design aid** for building and testing Jinja2 templates. It combines YAML data with a Jinja2 template and renders the output in a browser, without requiring a full Ansible playbook run or any network devices.
It is listed in the official Ansible community documentation under "Other Tools and Programs" as a template designer for automation.
## Why It Fits the "Template Design Aid" Group

Unlike `ansible-lint` and `astl`, which are **quality gates** that check files after they are written, TD4A is a **creation aid**. It helps you iterate on a template by seeing the rendered result immediately, without running a playbook. The distinction matters: linting tells you what is wrong with a file; TD4A lets you see what a template _produces_ as you build it.

## Docker Compose

TD4A is distributed as a container image (`cidrblock/td4a`). The compose file below runs it on port `5000`, with optional mounts for custom filter plugins and an Ansible inventory.

```yaml
services:
  td4a:
    image: cidrblock/td4a:latest
    container_name: td4a
    restart: unless-stopped
    ports:
      - "5000:5000"
    # Optional: mount custom Jinja2 filter plugins
    # volumes:
    #   -./filter_plugins:/filter_plugins
    # Optional: mount an Ansible inventory for variable access
    #   -./inventory:/inventory
    # Edit the command to include the mounted volumes
    # command: td4a-server -m jinja2 -f /filter_plugins -i /inventory
```

## Modes

TD4A supports two operating modes, selectable via `-m` 

| Mode               | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| `jinja2` (default) | Build and render Jinja2 templates              |
| `schema`           | Build and validate a JSON schema for your data |

To run in schema mode, add `-m schema` to the container command then restart.

```yaml
command: td4a-server -m schema
```
## UI Features

The interface is divided into three panes :
1. **DATA** — YAML data is provided here
2. **TEMPLATE** — the Jinja2 template to be rendered
3. **RESULT** — populated after clicking the render button

The workflow is straightforward: paste YAML into DATA, write or paste a Jinja2 template into TEMPLATE, click render, and inspect RESULT. This allows rapid iteration on template logic without running a playbook.

## Optional Configuration

### Custom Filter Plugins

TD4A supports loading custom Jinja2 filter plugins from a directory. Mount the directory and pass `-f` :

```yaml
volumes:
  -./filter_plugins:/filter_plugins
command: td4a-server -f /filter_plugins
```

### Ansible Inventory

An Ansible inventory can be mounted and loaded with `-i`, giving the template access to inventory variables. A vault password can be supplied with `-v`

```yaml
volumes:
  -./inventory:/inventory
command: td4a-server -i /inventory -v 'my_vault_password'
```

Multiple inventories can be specified by repeating `-i`.
### CouchDB Storage (Optional)

TD4A can store data and templates in a CouchDB instance, enabling a link button in the UI. This is disabled by default and requires a pre-existing CouchDB. Enable it via environment variables

```yaml
environment:
  COUCH_USERNAME: admin
  COUCH_PASSWORD: password
  COUCH_URL: http://192.168.1.5:5984/td4a
```
