# ansible-system_journald

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_journald-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_journald)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_journald.svg)](https://github.com/lotusnoir/ansible-system_journald/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_journald?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_journald)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_journald)](https://galaxy.ansible.com/lotusnoir/system_journald)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Configures systemd-journald via /etc/systemd/journald.conf, using a simple key/value dict rendered as-is under the [Journal] section. Optionally wipes the persistent journal directory. With default variables (empty journald_config), this role changes nothing on the system.

Supports Ubuntu (focal, jammy, noble, resolute), Debian (buster, bullseye, bookworm, trixie), Rocky/OracleLinux/RedHat (8, 9, 10). journald_config keys/values are rendered as-is in /etc/systemd/journald.conf under a single [Journal] section — see `man journald.conf` for the full list of supported directives (Storage, Compress, SystemMaxUse, ForwardToSyslog, MaxFileSec, RateLimitBurst, etc., all commented out as examples in defaults/main.yml).

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 11.7 s | 9.8 s | 1 |
| debian12 | 8.2 s | 7.8 s | 1 |
| debian13 | 12.8 s | 8.7 s | 1 |
| oraclelinux10 | 3.0 s | 2.2 s | 1 |
| oraclelinux8 | 12.9 s | 10.3 s | 1 |
| oraclelinux9 | 13.3 s | 10.0 s | 1 |
| redhat10 | 2.4 s | 2.1 s | 1 |
| redhat8 | 13.4 s | 9.3 s | 1 |
| redhat9 | 13.3 s | 9.7 s | 1 |
| rocky10 | 3.0 s | 2.1 s | 1 |
| rocky8 | 14.0 s | 8.3 s | 1 |
| rocky9 | 10.8 s | 8.8 s | 1 |
| ubuntu22 | 12.0 s | 8.3 s | 1 |
| ubuntu24 | 14.9 s | 7.9 s | 1 |
| ubuntu26 | 13.7 s | 9.6 s | 1 |
| **Mean** | **10.6 s** | **7.7 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Journald configuration

| Variable | Default | Description |
|----------|---------|--------------|
| `journald_config` | `{}` | Dict of journald.conf directives (e.g. {Storage: persistent, SystemMaxUse: 500M, Compress: 'yes'}), rendered verbatim under [Journal]. Also written in /etc/systemd/journald.conf.d/99-ansible.conf, which wins over the files of the distribution. Left empty (default), the role does not touch /etc/systemd/journald.conf at all — no template is deployed, systemd keeps its own built-in defaults. |
| `journald_wipe_persistent` | `false` | Delete the content of /var/log/journal. The empty directory is created again, unless Storage is volatile or none: without it, the logs would stay in memory. Destructive and irreversible — no backup is taken. |
| `journald_audit` | `true` | Copy the audit messages of the kernel in the journal, as systemd does by default. When false, `systemd-journald-audit.socket` is masked: auditd still writes these messages in `/var/log/audit`, but they no longer fill the journal. |

No internal-only variables — vars/main.yml does not exist in this role.

### Notes

> With many audit rules, the audit messages can fill `SystemMaxUse` within minutes, and the other logs are lost. Set `journald_audit: false` on the hosts where auditd runs. Do not use `Audit: 'no'` in journald_config for this: it turns off the audit of the kernel, so auditd too.
>
> journald_config content is NOT validated before being written: there is no reliable systemd tool to validate journald.conf syntax ahead of time (systemd-analyze verify validates unit files, not journald.conf, and rejects the staging file Ansible uses). An invalid key or malformed value is applied as-is, and the subsequent journald restart could fail to start or silently ignore the bad directive — review `man journald.conf` carefully and test with --check/--diff before rolling out to a fleet.
>
> journald_config and journald_wipe_persistent are independent: you can wipe the persistent journal without changing the configuration, or change the configuration without wiping anything.
>
> Changing journald_config (file content change) and wiping /var/log/journal both notify the same 'Restart systemd-journald' handler — a single restart happens at the end of the play even if both actions ran.
>
> journald_wipe_persistent is destructive: /var/log/journal is removed without backup. All persistent log history on the host is lost. Use with care, especially combined with Storage=volatile which would then permanently stop persistent logging until reverted.
>
> With Storage unset in journald_config (or journald_config left empty), systemd falls back to its own default (persistent if /var/log/journal exists, volatile otherwise) — the role does not force a particular storage mode unless you set it explicitly.
>

## Generated files layout

```text
/etc/systemd/system/systemd-journald-audit.socket (link to /dev/null, when journald_audit is false)
/etc/systemd/journald.conf.d/99-ansible.conf (same content, only if journald_config is non-empty)
/etc/systemd/journald.conf             (only if journald_config is non-empty)
/var/cache/ansible/<role_name>          (success run flag, Debian/RedHat only, when success_run_flag is true)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Distribution support check, success run flag creation. |
| `journald_config` | journald.conf template deployment only. |
| `journald_audit` | Audit socket of journald only. |
| `journald_wipe` | Persistent journal directory wipe only. |

## Handlers

| Handler | Description |
|---------|--------------|
| `Restart systemd-journald` | Restarts systemd-journald.service after a journald.conf change, a change of the audit socket and/or a persistent journal wipe. |

## Examples

Default behavior: journald_config is empty, the role changes nothing.

```yaml
---
- hosts: system_journald
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_journald # or lotusnoir.base.system_journald
  vars: {}
```

Force persistent storage with size/retention limits and forward to syslog.

```yaml
---
- hosts: system_journald
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_journald # or lotusnoir.base.system_journald
  vars:
    journald_config:
      Storage: persistent
      Compress: "yes"
      SystemMaxUse: 500M
      SystemMaxFileSize: 50M
      MaxFileSec: 1week
      ForwardToSyslog: "yes"
```

Keep logs in memory only (volatile), useful for ephemeral/ci hosts with tight disk constraints.

```yaml
---
- hosts: system_journald
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_journald # or lotusnoir.base.system_journald
  vars:
    journald_config:
      Storage: volatile
      RuntimeMaxUse: 50M
```

One-off cleanup of accumulated persistent journal history (e.g. before decommissioning or after a disk space incident).

```yaml
---
- hosts: system_journald
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_journald # or lotusnoir.base.system_journald
  vars:
    journald_wipe_persistent: true
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
