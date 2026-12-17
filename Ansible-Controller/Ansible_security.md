[:m: Main](/README.md) [:arrow_left: Back](Ansible_controller.md)

# Security Scanning

## 1) ansible-security-scanner's Relationship to KICS

`ansible-security-scanner` and KICS are complementary rather than overlapping:

| Tool                       | Focus                                                                      | When to use                                      |
| -------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------ |
| `ansible-security-scanner` | Attack patterns, secrets, supply-chain risk, code-level malicious patterns | Every commit/PR (quick), release audit (deep)    |
| KICS (Docker)              | Cloud resource configuration misconfigurations, infrastructure compliance  | Periodic or pre-deployment infrastructure checks |

KICS's Ansible coverage is centered on cloud platform configuration (especially AWS) - S3 public access, unencrypted EBS, open security groups, hardcoded passwords. `ansible-security-scanner` focuses on code-level attack patterns and credentials.

# 2) ansible-security-scanner: Two-Tier Scanning

`ansible-security-scanner` is a static SAST scanner for Ansible playbooks, roles, collections, task files, vars, and inventories. It detects malicious code, RCE, command and template injection, hardcoded credentials, supply-chain risk, unauthorized cloud access, lateral movement, and reverse shells. It ships 1,167 rules across 31 categories and maps findings to CWE, OWASP Top 10, OWASP ASVS, MITRE ATT&CK, NIST, and CIS.

It is a **static, pattern-based** scanner - one layer in a defense-in-depth strategy, to be paired with runtime controls such as approval gates, execution-environment lockdown, network egress policy, and code review. It is not a runtime or dynamic scanner.

## Why Two Tiers

The tool has no built-in "quick/deep" mode switch. Two tiers are implemented through different CLI flags and exit-code strategies:

|Tier|Script|Strategy|When to run|
|---|---|---|---|
|**Quick**|`sec-scan-quick.sh`|`--exit-zero`, report only|Periodic, advisory, scheduled|
|**Deep**|`sec-scan-deep.sh`|`--no-suppressions`, `--fail-on-suppressed`|Release gate, audit|

The quick tier never fails the build, so it can run unattended on a timer. The deep tier exposes findings that were silenced with inline `# nosec` / `# noqa` directives and fails when any are found, making it suitable as a gate.

## Quick Scan Script

```bash
#!/usr/bin/env bash
# Advisory periodic scan. Never fails the build.
set -euo pipefail
source ~/services/.ara/bin/activate
SCAN_DIR="${1:-/path/to/ansible}"
OUTPUT_DIR="${2:-/path/to/security-reports}"
DATE="$(date +%F)"
mkdir -p "$OUTPUT_DIR"
ansible-security-scanner \
  --directory "$SCAN_DIR" \
  --output "$OUTPUT_DIR/quick-scan-${DATE}.sarif" \
  --exit-zero \
  --jobs 4
```

**Key behavior:**
- `--exit-zero` forces exit code 0 regardless of findings, so the script can run under systemd timers without triggering failure handling.
- The output format is inferred from the `.sarif` extension - no `--format` flag is needed.
- `--jobs 4` runs file scans in parallel.

## Deep Scan Script

```bash
#!/usr/bin/env bash
# Release gate. Fails on CRITICAL/HIGH or on any suppressed finding.
set -euo pipefail
source ~/services/.ara/bin/activate
SCAN_DIR="${1:-/path/to/ansible}"
OUTPUT_DIR="${2:-/path/to/security-reports}"
DATE="$(date +%F)"
mkdir -p "$OUTPUT_DIR"
ansible-security-scanner \
  --directory "$SCAN_DIR" \
  --output "$OUTPUT_DIR/deep-scan-${DATE}.sarif" \
  --no-suppressions \
  --fail-on-suppressed \
  --jobs 4
```

**Key behavior:**
- `--no-suppressions` ignores all inline `# nosec` / `# noqa` directives, so findings that were previously silenced are reported.
- `--fail-on-suppressed` makes the script exit non-zero if any finding was suppressed. Combined with the previous flag, this turns every suppressed finding into a gate failure.
- Exit codes: `0` = no CRITICAL/HIGH findings; `1` = at least one HIGH finding; `2` = at least one CRITICAL finding, or a suppression gate failure.

## 2) KICS

KICS (Keeping Infrastructure as Code Secure) is Checkmarx's open-source static analysis tool for Infrastructure as Code. It scans Terraform, CloudFormation, Kubernetes, Docker, Ansible, Helm, and other IaC formats for security vulnerabilities, compliance issues, and misconfigurations. It ships with a large built-in query library (2,400+ queries) and produces JSON, SARIF, HTML, and other report formats.

KICS is a **headless CLI tool** - no web interface, no daemon, no network port, no credentials. This makes it straightforward to schedule and automate.

## How KICS Handles Ansible

KICS supports Ansible files with `.yaml` extension. There is one important limitation to understand:

**Ansible identification is done by exclusion.** When a YAML file is not recognized as CloudFormation, Google Deployment Manager, Helm, Kubernetes, or OpenAPI, KICS treats it as Ansible. This means other YAML files (e.g., GitHub Actions workflows) may be misidentified as Ansible. You can suppress this by adding `#kics-scan ignore` at the top of the file.

**Ansible Vault decryption** is supported on the fly via the `ANSIBLE_VAULT_PASSWORD_FILE` environment variable.

**Ansible Inventory files** (`.ini`, `.json`, `.yaml`) are also supported.

**What KICS Ansible queries detect**: hardcoded passwords in tasks and vars, commands run as root without `become_user`, insecure SSH configuration, exposed secrets in templates, unsafe module arguments. The built-in Ansible queries are heavily weighted toward **cloud resource configuration** (especially AWS) - S3 public access, unencrypted EBS, open security groups, publicly accessible RDS, and similar misconfigurations.

## Docker Compose

KICS officially recommends the Docker image; GitHub release binaries have been deprecated since v1.5.2. Create `~/services/.ara/kics-compose.yml`:

```yaml
services:
  kics:
    image: checkmarx/kics:latest
    container_name: kics
    volumes:
      - ~/services/ansible.hosts:/path
      - ~/services/.ara/kics-reports:/reports
    command: >
      scan -p /path
      -t Ansible
      --report-formats json,sarif
      --output-path /reports
      --output-name kics-ansible
```
Start a scan with:

```bash
cd ~/services/.ara
docker compose -f kics-compose.yml run --rm kics
```

**Key flags explained**:

|Flag|Purpose|
|---|---|
|`-p /path`|Path to scan (mounted volume)|
|`-t Ansible`|Restrict to Ansible platform type only|
|`--report-formats json,sarif`|Output formats|
|`--output-path /reports`|Report destination|
|`--output-name kics-ansible`|Report filename prefix (default: `results`)|

The `-t Ansible` restriction is important. Without it, KICS will also scan other IaC types it detects in the mounted directory, and the Ansible-by-exclusion behavior means unrelated YAML may be swept in.

**UBI image UID/GID note**: The UBI8-based image runs as UID 1000/GID 1000. If you use bind mounts and encounter permission issues, override with `-u $UID:$GID`.

## When to Run KICS

KICS is a **periodic compliance check**, not a per-commit gate. Its Ansible queries target infrastructure configuration - whether your AWS resources are configured securely - rather than whether your playbook contains malicious code. Run it on a schedule (daily or weekly) and before infrastructure deployments.

## Exit Codes and CI Gating

KICS exit codes follow a convention where **non-zero identifies the highest severity found**, making the same command directly usable as a CI gate. To fail a pipeline on high/critical findings:

```bash
kics scan -p /path -t Ansible --fail-on high,critical
```

The `--ignore-on-exit` flag controls which non-zero exits to ignore: `all`, `results`, `errors`, or `none` (default).

