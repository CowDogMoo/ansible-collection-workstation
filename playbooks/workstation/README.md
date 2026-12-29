# Ansible Playbook: Workstation

This playbook sets up a complete development workstation with user management,
ZSH configuration, ASDF version manager, AI development tools (Fabric,
Claude Code, Antigravity, Codex, herdr, and firstmate), logging, and Go Task on Ubuntu, Debian, and macOS systems.

---

## Base Requirements

- Ansible 2.14 or higher.
- Python packages. Install with:

  ```bash
  python3 -m pip install --upgrade \
    ansible-core \
    molecule \
    molecule-docker \
    "molecule-plugins[docker]"
  ```

---

## Usage

### Basic Playbook Execution

```bash
ansible-playbook workstation.yml -i inventory
```

### Local Machine Setup

Host-specific settings live in `host_vars/<hostname>.yml` (or a
`host_vars/<hostname>/` directory) and only load when the inventory hostname
matches. Target your machine by its short hostname, from the repo root:

```bash
ansible-playbook playbooks/workstation/workstation.yml \
  -i "$(hostname -s)," -c local

# Limit the run to one role with its tag
ansible-playbook playbooks/workstation/workstation.yml \
  -i "$(hostname -s)," -c local --tags claude
```

Running without `-i` targets plain `localhost`, which matches no host_vars
file, so roles would fall back to their defaults and rewrite files such as
`~/.claude/settings.json` without the machine's settings. The playbook refuses
that: its first task fails when the target host has no host_vars entry and
prints the command to use instead. To run on role defaults deliberately (CI, a
fresh generic machine), pass `-e workstation_allow_missing_host_vars=true`.

Run from the repo root, Ansible uses the repo's `ansible.cfg` instead of
`~/.ansible.cfg`. It enables the `community.general.log_plays` callback, which
writes each task result to `~/ansible-logs/hosts/<inventory hostname>`.
Grafana Alloy, set up by this playbook's `alloy` step, tails that directory and
ships it to Loki for the Ansible dashboard. To keep a throwaway test run off the dashboard, override the
callback list for that run:

```bash
ANSIBLE_CALLBACKS_ENABLED=ansible.posix.profile_tasks \
  ansible-playbook test.yml -i localhost, -c local
```

### With specific hosts

```bash
ansible-playbook workstation.yml -i inventory --limit "dev-workstations"
```

---

## Testing

This playbook includes Molecule tests. To test the playbook:

```bash
# Run the full test sequence
molecule test

# Or run individual steps
molecule converge    # Deploy the playbook
molecule idempotence # Test idempotency
molecule verify      # Run verification tests
molecule destroy     # Clean up test instances
```

Molecule runs Ansible with its own generated config, so test runs don't write
to `~/ansible-logs/hosts` and don't show up on the Ansible dashboard.

---

## Example Inventory

### Local Setup

Name the host after the machine's hostname so its host_vars load:

```ini
[all]
bringer-of-despair ansible_connection=local
```

### Remote Workstations

```ini
[dev_workstations]
dev1 ansible_host=192.168.1.50
dev2 ansible_host=192.168.1.51

[dev_workstations:vars]
ansible_user=ubuntu
ansible_become=yes
```

---

## Roles Included

This playbook includes the following roles in order:

1. **logging** - Sets up log directories and log rotation
1. **alloy** - Configures Grafana Alloy (from `templates/config.alloy.j2`) for
   continuous log shipping to Loki. Ansible run logs keep `job="ansible"`;
   everything else ships under `job="workstation"`, with common credential
   patterns redacted and per-file metadata stored as Loki v13 structured
   metadata. macOS ships Claude Desktop logs, Claude Remote Control
   (`~/logs/claude-remote-control/*.log`) and local daemon (`~/logs/*.log`)
   logs, Antigravity and Codex logs, and security events (a scoped
   Unified Logging LaunchAgent, `com.cowdogmoo.macos-security-log-stream`,
   writing logrotated NDJSON). Linux ships only the systemd journal: the
   packaged service runs as the `alloy` system user, whose home holds neither
   the application logs nor the Ansible run logs. The
   `workstation_alloy_ship_*` toggles in `group_vars/all.yml` turn each group of
   workstation sources on or off; override them per host in `host_vars`.
   On macOS the playbook also binds Alloy's HTTP server (admin UI) to
   `127.0.0.1:12345` through Homebrew's `etc/alloy/extra-args.txt`, and when a
   host sets `workstation_alloy_loki_username` and
   `workstation_alloy_loki_password_ref` (an `op://` reference) it reads that
   password once per run, writes it to a 0600 `loki-push-password` file beside
   `config.alloy`, and adds a `basic_auth` block to the Loki endpoint. If the
   1Password CLI can't read it (missing, signed out, or no access) and no
   password file is left from an earlier run, Alloy keeps pushing without
   credentials
1. **user_setup** - Creates and configures system users
1. **zsh_setup** - Installs and configures ZSH with Oh-My-Zsh
1. **asdf** - Installs ASDF version manager and language runtimes
   (Go, Python, Ruby, etc.)
1. **fabric** - Installs Fabric AI framework via Go packages
1. **claude_code** - Installs and configures Claude Code CLI with hooks, and on
   macOS runs `claude remote-control` hosts as LaunchAgents for the directories
   in a private `~/.config/claude-rc/hosts.yml` (see
   [the role's Remote Control guide](../../roles/claude_code/docs/REMOTE_CONTROL.md))
1. **codex** - Installs the Codex CLI and manages its global `AGENTS.md`,
   execpolicy rules, and hooks (see [the role's README](../../roles/codex/README.md))
1. **herdr** - Installs herdr, keeps it current, and configures it and its agent integrations
1. **firstmate** - Clones the firstmate agent distro, keeps it current with its guarded updater, and installs its dispatch gate (no sessions started)
1. **go_task** - Installs Go Task runner
