# Fail2ban automation with ansible

## Installation steps

- Go to you ansible project folder
- Add following to your requirements file

```
- src: https://github.com/PHKA-ZIM/ansible-role-fail2ban
  name: ansible-role-fail2ban
```

- Install to project roles path
```
ansible-galaxy install -r requirements.yml --roles-path ./roles
```

## Use ansible-role-fail2ban

- Import role and override role variables, e.g.
```
- name: Setup fail2ban
  roles:
    - role: ansible-role-fail2ban
      vars:
        fail2ban_ignoreip:
          - 192.0.2.0/24
        fail2ban_nginx_access_logs: /var/log/vhosts/*/access.log
        fail2ban_nginx_error_logs: /var/log/vhosts/*/error.log
```

- Log paths can be a glob or a list, e.g. one entry per domain
```
fail2ban_nginx_access_logs: "{{ domains | map('regex_replace', '^(.*)$', '/var/log/vhosts/\\1/access.log') | list }}"
```

- Globs are resolved when fail2ban starts or reloads. Log folders of new domains are watched after the next reload.

- All available role vars can be found in `defaults`

## Jail sets

Each set is written to its own file in `/etc/fail2ban/jail.d/` and can be switched off separately.

| Set | Variable | Jails | Ban |
|---|---|---|---|
| sshd | `fail2ban_sshd_enabled` | sshd | default |
| recidive | `fail2ban_recidive_enabled` | recidive (repeat offenders, all ports) | 1w |
| nginx | `fail2ban_nginx_enabled` | nginx-http-auth, nginx-bad-request, nginx-botsearch, nginx-limit-req (off), nginx-forbidden (off) | default, botsearch 10h |
| scanner | `fail2ban_scanner_enabled` | nginx-scanner (own filter: hidden files, backups, web shells, router/VoIP probes, path traversal, shellshock/log4shell injection, scanner user agents) | 10h on first request |
| proxy | `fail2ban_proxy_enabled` | nginx-proxy (own filter: open proxy attempts with absolute URL or CONNECT) | 10h on first request |
| php | `fail2ban_php_enabled` | php-url-fopen | 10h on first request |
| wordpress | `fail2ban_wordpress_enabled` | wordpress-probe (own filter, only for hosts without WordPress) | 10h on first request |
| custom | `fail2ban_custom_jails` | own jails | - |

Single values of a jail are changed by overriding the whole dict of its set, e.g. `fail2ban_nginx_jails`.

- A disabled set only removes the role's own file. Debian enables the `sshd` jail itself, so to switch it off set `enabled: false` in `fail2ban_sshd_jails` instead of disabling the set.
- Every enabled jail needs at least one existing log file, otherwise fail2ban does not start. The role checks this before writing the config and fails with the names of the affected jails.
- With ufw a banned ip is blocked on all ports, not only on the port of the jail.

## Requirements

- Debian
- `ufw` is installed and active, if `fail2ban_banaction` is `ufw` (default). The role fails otherwise, see `fail2ban_ufw_check`. ufw needs at least one own rule (e.g. allow ssh), because bans are inserted at position 1.
