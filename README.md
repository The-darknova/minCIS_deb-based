# Debian-based System Configuration Hardening (minCIS_deb-based)

This project provides a production-grade, highly modular, and idempotent Ansible playbook designed to automatically harden Debian-based Linux systems. It drastically reduces the attack surface, implements mandatory access controls, hardens the kernel and filesystem, and enforces strict authentication policies based on industry-standard security guidelines.

## 🚨 Caution(s) 🚨

Executing this playbook will apply deep system modifications that may interfere with existing services or standard system behaviors. Please note that this is exclusively a **remediation tool**, designed to be deployed only *after* a proper security audit has been performed.

- **Thoroughly Test Before Deployment:** It is strongly recommended to apply these changes in a sterile staging or testing environment prior to any production roll-out.
- **Assumes a Clean Installation:** These roles were specifically engineered and tested against a fresh installation of Debian/Ubuntu. If you are applying them to a pre-existing environment, manually review the configurations beforehand to accommodate any site-specific operational requirements.
- **Not for EOL Systems:** This procedure is not valid for End-Of-Life (EOL) systems.

---

## 🏗 Architecture

The playbook follows a modular Role-Based architecture, making it easy to turn specific hardening features on or off as needed.

### Directory Structure

```text
minCIS_deb-based/
├── .ansible-lint                    # Ansible Lint profile configuration
├── .yamllint                        # YAML formatting & lint rules
├── .github/workflows/lint.yml       # CI pipeline (yamllint, syntax-check, ansible-lint)
├── Debian_based_hardening_v3.md     # Comprehensive manual hardening guide
├── ansible.cfg                      # Ansible timeout & escalation settings
├── inventory.ini                    # Server inventory targeting your environments
├── requirements.yml                 # Required Ansible Galaxy collections
├── site.yml                         # Master playbook defining role execution order & tags
├── group_vars/
│   ├── all.yml                      # Global feature toggles for all hardening metrics
│   └── <env>/                       # Optional per-environment overrides (e.g., test_nodes, production_nodes)
│       ├── vars.yml                 # Plain-text environment overrides
│       └── vault.yml                # Encrypted environment secrets (ignored by git)
├── host_vars/                       # Per-host connection details & secrets (ignored by git)
│   └── <hostname>/
│       ├── vars.yml                 # Host IP, username, auth method, vault references
│       └── vault.yml                # Encrypted host SSH / become passwords
└── roles/                           # Modular hardening roles (with defaults/main.yml)
    ├── access_control/              # AppArmor, Auditd, and Journald enforcement
    ├── auth_ssh/                    # SSH, PAM policies, Sudo restrictions, Banners
    ├── common_handlers/             # Global handlers (Reboot, SSH, GRUB, UFW, etc.)
    ├── filesystem/                  # Secure mount options and FS blacklisting
    ├── kernel_boot/                 # Kernel sysctl, coredumps, GRUB permissions
    ├── network_firewall/            # Network sysctl, UFW, exotic protocols removal
    ├── package_mgmt/                # APT security and legacy service purging
    └── time_sync/                   # Time synchronization (Chrony)
```

### Execution Flow (`site.yml`)

The main playbook defaults to the `test_nodes` group via `target_hosts | default('test_nodes')` (you can target other inventory groups with `-e target_hosts=production_nodes`) and executes the following roles sequentially:

1. **`common_handlers`**: Consolidates global handlers (e.g., `Restart SSH`, `Reboot System`, `Update GRUB`, `Reload UFW`) invoked by multiple roles.

2. **`filesystem`**:
   - Blacklists obsolete and high-risk filesystem modules (cramfs, jffs2, hfs, usb-storage, etc.).
   - Enforces strict mount options (`nodev`, `nosuid`, `noexec`) on sensitive partitions (`/tmp`, `/var`, `/home`, etc.).

3. **`package_mgmt`**:
   - Disables weak APT dependencies (`Recommends` and `Suggests`).
   - Secures APT repository file permissions.
   - Purges legacy network services, graphical interfaces (GDM3/X11), and unnecessary daemons.
   - Restricts `cron` and `at` access to `root` only.

4. **`time_sync`**:
   - Installs and configures **Chrony** for accurate network time synchronization.

5. **`access_control`**:
   - Installs and enforces **AppArmor** profiles and restricts unprivileged namespaces.
   - Installs **Auditd** with strict CIS rules, backlog limits, and low disk space warnings.
   - Configures **Journald** for persistent local storage, compression, and log isolation.
   - Automatically injects AppArmor and Auditd kernel parameters into the GRUB bootloader.

6. **`kernel_boot`**:
   - Secures `/boot/grub/grub.cfg` permissions to prevent local tampering.
   - Applies strict Kernel Sysctl hardening (enables ASLR, restricts dmesg, protects symlinks/hardlinks).
   - Disables core dumps and removes debugging tools like prelink/apport.

7. **`network_firewall`**:
   - Blacklists exotic networking protocols (dccp, tipc, rds, sctp).
   - Secures the TCP/IP stack via Sysctl (disables IP forwarding, enables SYN cookies, logs martians).
   - Installs and configures **UFW** (Uncomplicated Firewall) with a strict default deny-all (in/out/routed) policy, explicitly allowing only inbound SSH and outbound DNS, NTP, Web, and ICMP traffic.

8. **`auth_ssh`**:
   - Deploys legal warning banners (`/etc/issue`, `/etc/issue.net`, `/etc/motd`).
   - Heavily restricts SSH daemon access (`PermitRootLogin no`, `X11Forwarding no`, `DisableForwarding yes`, with `auth_ssh_password_auth` configurable in defaults).
   - Implements strict **PAM** password complexity (`dictcheck`), history (`pwhistory`), and explicit lockout profiles (`faillock`).
   - Enforces strict file permissions on critical system authentication files (`shadow`, `gshadow`, `shells`, `opasswd`).
   - Enables detailed Sudo auditing and secures shell profiles (`TMOUT`, `umask`).

---

## ⚙️ Configuration & Toggles

Ansible loads variables automatically in ascending order of precedence (later layers override earlier ones):
1. `roles/*/defaults/main.yml` - Role defaults (banner URL, NTP pools, SSH/PAM thresholds, UFW ports, `auditd` full-disk behavior).
2. `group_vars/all.yml` - Global feature toggles (`hardening_*`) shared across every environment.
3. `group_vars/<env>/` (`vars.yml` and `vault.yml`) - Group-level overrides per environment (e.g., `test_nodes`, `production_nodes`).
4. `host_vars/<hostname>/` (`vars.yml` and `vault.yml`) - Host-specific settings and credentials (e.g., per-host usernames, SSH keys/passwords, and `become` passwords).

Every hardening metric corresponds to a toggle variable, allowing highly granular control:

```yaml
# Examples of toggles in group_vars/all.yml:
hardening_fs_disable_modules: true
hardening_apt_update: false # Opt-in: full OS package upgrade
hardening_apparmor_enable: true
hardening_ufw_enable: true
hardening_ssh_secure: true
hardening_pam_secure: true
hardening_time_sync: false
hardening_auditd_space_warn: false
hardening_pam_pwhistory: false
```

Role-specific settings (banner URL, NTP pools, SSH/PAM thresholds, UFW ports, `auditd` full-disk behavior) can also be overridden from each role's `defaults/main.yml` inside `group_vars/all.yml`, `group_vars/<env>/vars.yml`, or `host_vars/<hostname>/vars.yml`.

If a configuration breaks an application, you can simply change its corresponding toggle to `false` and re-run the playbook to bypass that specific restriction without disabling the entire role.

---

## 🚀 Setup and Execution Instructions

> [!NOTE]
> For more in-depth information, architectural concepts, and manual step-by-step equivalents, please refer to the comprehensive [Debian_based_hardening_v3.md](Debian_based_hardening_v3.md) guide included in this repository.

### 1. Environment and Policy Customization

Before running the playbook, you must align the configuration with your specific environment and company policies:
- **Inventory Settings:** Edit `inventory.ini` to organize target hostnames into logical groups (`[test_nodes]`, `[production_nodes]`). Keep hostnames only in `inventory.ini` and place IPs, usernames, and secrets inside `host_vars/<hostname>/`.
- **Legal Warning Banner:** Override `auth_ssh_banner_url` and `auth_ssh_banner_text` in `group_vars/all.yml` (or per environment in `group_vars/<env>/vars.yml`) to match your organization's official login warning policy.

### 2. Pre-flight Security Verification

> [!WARNING]
> **SSH Keys Recommended!** The `auth_ssh` role disables root login (`PermitRootLogin no`) and enforces strict PAM lockout (`faillock`), while leaving `auth_ssh_password_auth: "yes"` in defaults. **You MUST ensure you have a standard user with `sudo` privileges or an SSH Key registered and authorized on the target servers before running this playbook.** If you set `auth_ssh_password_auth: "no"` without an SSH key, you will lock yourself out permanently.
>
> **Test Environment First!** These changes drastically limit system capabilities. Certain non-standard applications and legacy protocols will break. **Always apply the playbook to `[test_nodes]` first** so you can tweak the toggles in `group_vars/all.yml` before touching production.

### 3. Securing Credentials & Multi-Environment Vars (`host_vars` & `group_vars`)

Never store plain-text credentials (`ansible_password`, `ansible_become_pass`) in `inventory.ini`. Instead, split non-secret variables (`vars.yml`) from encrypted secrets (`vault.yml`) using Ansible's automatic `host_vars/<hostname>/` and `group_vars/<env>/` directories.

> [!NOTE]
> `.gitignore` already excludes `host_vars/`, `group_vars/*/vault.yml`, `*vault*.yml`, and `.vault_pass*` so real IPs, usernames, and encrypted vaults stay out of Git history. Use distinct `--vault-id` labels (for example `test@prompt` and `prod@prompt`) so environments do not share the same Vault password.

#### A. Per-Host Credentials (`host_vars/<hostname>/`)
Use `host_vars/<hostname>/` when each device has its own username, mixes SSH password and SSH key authentication, and requires a unique `become` password.

1. Keep `inventory.ini` limited to group memberships and hostnames:

```ini
[test_nodes]
deb-node-01
deb-node-02

[production_nodes]
deb-prod-01
deb-prod-02

[debian_servers:children]
test_nodes
production_nodes
```

2. Configure a password-authenticated host (`host_vars/deb-node-01/`):

`host_vars/deb-node-01/vars.yml`:
```yaml
---
ansible_host: 192.168.1.101
ansible_user: admin_node01
ansible_password: "{{ vault_ssh_pass }}"
ansible_become_pass: "{{ vault_become_pass }}"
```

`host_vars/deb-node-01/vault.yml` (encrypt with `ansible-vault`):
```yaml
---
vault_ssh_pass: "unique_ssh_password_01"
vault_become_pass: "unique_sudo_password_01"
```

3. Configure an SSH-key host with its own `become` password (`host_vars/deb-node-02/`):

`host_vars/deb-node-02/vars.yml`:
```yaml
---
ansible_host: 192.168.1.102
ansible_user: admin_node02
ansible_ssh_private_key_file: ~/.ssh/id_ed25519
ansible_become_pass: "{{ vault_become_pass }}"
```

`host_vars/deb-node-02/vault.yml` (encrypt with `ansible-vault`):
```yaml
---
vault_become_pass: "unique_sudo_password_02"
```

4. Encrypt the per-host vault files using the environment's Vault ID:

```bash
ansible-vault encrypt --vault-id test@prompt host_vars/deb-node-01/vault.yml host_vars/deb-node-02/vault.yml
```

> [!IMPORTANT]
> Install `sshpass` on your Ansible control node (`apt install sshpass` / `dnf install sshpass` / `pacman -S sshpass`) whenever any host connects via `ansible_password`.

#### B. Grouped Environment Vars & Vaults (`group_vars/<env>/`)
Use `group_vars/<env>/` to share policy overrides and environment-wide secrets (such as custom NTP servers, banners, SSH ports, or shared registration tokens) across all hosts in `test_nodes` or `production_nodes`.

1. **Test environment (`group_vars/test_nodes/`)**:

`group_vars/test_nodes/vars.yml`:
```yaml
---
hardening_apt_update: true
auth_ssh_banner_url: "https://test.changeme.com"
time_sync_ntp_pools:
  - "{{ vault_ntp_pool }}"
```

`group_vars/test_nodes/vault.yml` (encrypted with `--vault-id test@prompt`):
```yaml
---
vault_ntp_pool: "ntp.test.changeme.com"
```

2. **Production environment (`group_vars/production_nodes/`)**:

`group_vars/production_nodes/vars.yml`:
```yaml
---
hardening_apt_update: false
network_firewall_ssh_port: "2222"
auth_ssh_banner_url: "https://changeme.com"
time_sync_ntp_pools:
  - "{{ vault_ntp_pool }}"
```

`group_vars/production_nodes/vault.yml` (encrypted with `--vault-id prod@prompt`):
```yaml
---
vault_ntp_pool: "ntp.prod.changeme.com"
```

3. Encrypt each environment vault with its own Vault ID:

```bash
ansible-vault encrypt --vault-id test@prompt group_vars/test_nodes/vault.yml
ansible-vault encrypt --vault-id prod@prompt group_vars/production_nodes/vault.yml
```

#### C. Alternative: Single Host-Credential Dictionary per Environment (`group_vars/<env>/`)
If you prefer managing **one** encrypted file per environment instead of a separate `host_vars/<hostname>/` directory for every server, store a `vault_hosts` dictionary keyed by `inventory_hostname` inside `group_vars/<env>/vault.yml` and map it dynamically in `group_vars/<env>/vars.yml` using `| default(omit)` for mixed SSH key / password hosts.

`group_vars/test_nodes/vars.yml`:
```yaml
---
ansible_host: "{{ vault_hosts[inventory_hostname].ip }}"
ansible_user: "{{ vault_hosts[inventory_hostname].user }}"
ansible_password: "{{ vault_hosts[inventory_hostname].ssh_pass | default(omit) }}"
ansible_ssh_private_key_file: "{{ vault_hosts[inventory_hostname].ssh_key | default(omit) }}"
ansible_become_pass: "{{ vault_hosts[inventory_hostname].become_pass }}"
```

`group_vars/test_nodes/vault.yml` (encrypt with `ansible-vault encrypt --vault-id test@prompt group_vars/test_nodes/vault.yml`):
```yaml
---
vault_hosts:
  deb-node-01:
    ip: 192.168.1.101
    user: admin_node01
    ssh_pass: "unique_ssh_password_01"
    become_pass: "unique_sudo_password_01"
  deb-node-02:
    ip: 192.168.1.102
    user: admin_node02
    ssh_key: "~/.ssh/id_ed25519"
    become_pass: "unique_sudo_password_02"
```

> [!TIP]
> Ensure `group_vars/*/vars.yml` is only committed if it contains no sensitive IPs or usernames (or add `group_vars/*/vars.yml` to `.gitignore` as well if you keep host IPs private). Remember that `sshpass` is still required on the Ansible control node whenever any host connects via `ansible_password`.

### 4. Installing Collections & Running the Playbook

Install required Ansible collections before the first run:

```bash
ansible-galaxy collection install -r requirements.yml
```

Deploy to the default `test_nodes` group:

```bash
ansible-playbook -i inventory.ini site.yml --vault-id test@prompt
```

Deploy to `production_nodes`:

```bash
ansible-playbook -i inventory.ini site.yml -e target_hosts=production_nodes --vault-id prod@prompt
```

You can also target a single host or specific roles:

```bash
ansible-playbook -i inventory.ini site.yml --limit deb-node-01 --tags network_firewall,auth_ssh --vault-id test@prompt
```

### 5. Post-Execution

Certain kernel parameters, GRUB changes, and filesystem mount configurations require a full reboot. After a successful Ansible run, it is highly recommended to restart the target servers. The playbook may attempt to orchestrate a reboot via handlers automatically if deep system modifications were detected.

---

***Authored by [Thedarknova]***
