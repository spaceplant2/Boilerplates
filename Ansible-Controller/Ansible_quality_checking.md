[:m: Main](/README.md) [:arrow_left: Back](Ansible_controller.md)

# Quality Checking

## 1) ansible-static-lint

`ansible-static-lint` (command: `astl`) is a **Go reimplementation of the subset of ansible-lint rules that can be decided from YAML source alone**. It provides quick lint feedback in contexts where starting Python and an Ansible runtime is too slow: editor-on-save, pre-commit hooks, and the fast tier of CI.

## Configuration Compatibility

`astl` reads ansible-lint's own config file, so one file drives both linters. Supported keys include `profile`, `skip_list`, `enable_list`, `warn_list`, `exclude_paths`, `ignore_file`, `loop_var_prefix`, `max_tasks`, `max_block_depth`, and `var_naming_pattern`. Inline `# noqa: <rule>` comments and `tags: [skip_ansible_lint]` are honoured, and `.ansible-lint-ignore` is read.
## VS Code Integration

Install via pipx or standalone binary, then point the Red Hat Ansible extension at it in user or workspace `settings.json`

```json
{
  "ansible.validation.lint.path": "/absolute/path/to/astl",
  "ansible.validation.lint.arguments": "",
  "ansible.validation.lint.autoFixOnSave": false,
  "ansible.executionEnvironment.enabled": false
}
```

Two migration details matter for an existing workspace:
- `ansible.validation.lint.arguments` **must be empty**. If it already holds ansible-lint flags (e.g. `--profile production`), every `astl` run will fail on the unknown flag. Move that policy into `.ansible-lint`.
- `ansible.executionEnvironment.enabled` must be **false**. When enabled, the extension runs ansible-lint inside a container and ignores `lint.path`, so `astl` never runs.

The extension passes `--offline` and `--nocolor`, which `astl` accepts. `--fix` is refused with a message naming the setting to turn off, since `astl` never rewrites files.
## Installation Options

| Method            | Command                                                | Notes                                 |
| ----------------- | ------------------------------------------------------ | ------------------------------------- |
| pip (in venv)     | `pip install ansible-static-lint`                      | Wheel contains native binary          |
| pipx              | `pipx install ansible-static-lint`                     | Isolated CLI                          |
| Homebrew          | `brew install arhuman/tap/ansible-static-lint`         | macOS/Linux                           |
| Standalone binary | Download from GitHub releases                          | Linux, macOS, Windows                 |
| pre-commit        | `repo: https://github.com/arhuman/ansible-static-lint` | `language: golang` bootstraps Go 3.0+ |

## CI Usage Pattern

The recommended pipeline runs both linters at different frequencies

| Tier | When                                | What runs      | Why                                                    |
| ---- | ----------------------------------- | -------------- | ------------------------------------------------------ |
| Fast | every push and PR                   | `astl`         | seconds, covers the 40 rules that block most pipelines |
| Deep | merge to default branch, or nightly | `ansible-lint` | the 11 runtime-dependent rules `astl` cannot decide    |

## 2) Ansible Lint

`ansible-lint` is the standard, community-backed linting tool for Ansible content. It checks playbooks, roles, and collections for practices and behavior that could potentially be improved. Unlike `ansible-static-lint` (`astl`), it runs with a full Ansible runtime, which means it can resolve collections, evaluate syntax, and apply rules that depend on runtime context.

This document assumes the division of labor described in the `astl` writeup: **`astl` handles the fast, static-only tier** (editor-on-save, pre-commit, every push), while **`ansible-lint` handles the deep tier** (merge to default branch, nightly, or pre-release validation).

## Configuration

`ansible-lint` loads configuration from a file in the project root, or from a file specified on the command line. Executing the linter from the project root is required for correct file discovery and dependency resolution. A minimal configuration for the deep tier:

```yaml
# .ansible-lint
profile: moderate
exclude_paths:
  - .cache/
  - docker-compose.yml
  - .github/
skip_list:
  - yaml[line-length]
warn_list:
  - experimental
```

## CI Usage (Deep Tier)

The recommended CI pattern runs `ansible-lint` at the deep tier, after `astl` has already gated the fast tier. A minimal GitLab CI job:
```yaml
ansible-lint:
  stage: lint
  script:
    - pip install ansible-lint
    - ansible-galaxy collection install -r ansible/requirements.yml
    - ansible-lint -c .ansible-lint ansible/playbooks ansible/roles
```

The linter needs collections installed before it runs; `ansible-galaxy collection install -r requirements.yml` is the standard prerequisite step. For GitHub Actions, the official `ansible/ansible-lint` action is available.
```yaml
- uses: ansible/ansible-lint@main
```
## Pre-Commit Hook

The upstream `ansible-lint` pre-commit hook has a behavior worth knowing: it sets `pass_filenames: false` and `always_run: true`, meaning it runs from the repository root and lets `ansible-lint` discover content, rather than linting only staged files. This is different from most pre-commit hooks. However, given the tiered approach, `ansible-lint` in pre-commit may be slower than desirable. The `astl` writeup positions pre-commit as the fast tier; `ansible-lint` belongs in CI or nightly runs.

## VS Code Integration

The Red Hat Ansible extension can run either `ansible-lint` or `astl`, configured via `ansible.validation.lint.path`. Since the `astl` writeup already covers pointing the extension at `astl` for fast editor feedback, the `ansible-lint` VS Code role is secondary. If you want `ansible-lint` in the editor, set.
```json
{
  "ansible.validation.lint.path": "ansible-lint",
  "ansible.validation.lint.autoFixOnSave": true
}
```

`autoFixOnSave` enables the `--fix` transforms on save, which `astl` does not support.
