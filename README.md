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

## Behind a load balancer

Behind a load balancer or WAF the firewall only sees the load balancer, so ufw cannot block clients. Use the nginx ban action for all web jails, sshd and recidive stay on ufw:

```
fail2ban_web_banaction: nginx-deny
fail2ban_ignoreip:
  - 10.240.0.21      # load balancer / WAF
```

- Bans are written as `<ip> 1;` to `/etc/nginx/fail2ban/<jail>.conf` and nginx is reloaded. `/etc/nginx/conf.d/fail2ban.conf` reads these files into the variable `$fail2ban_banned` (geo block).
- Every server block has to include the snippet once, it returns 403 for banned ips. It runs before all locations, so it also applies to locations with their own `allow`/`deny` rules:
```
server {
    include /etc/nginx/snippets/fail2ban.conf;
    ...
}
```
- Repeat offenders (recidive, 1 week) are banned in ufw and in nginx.
- Unban happens through fail2ban only (after bantime or `fail2ban-client unban <ip>`): the line is removed from the jail file and nginx is reloaded gracefully. Do not edit the files by hand.
- nginx must know the client ip (real_ip module). If it is not configured yet, set `fail2ban_nginx_real_ip_from` and the role adds it to `/etc/nginx/conf.d/fail2ban.conf`.
- Always put the load balancer into `fail2ban_ignoreip`, otherwise a request logged with its ip could block the whole site. Ips in `fail2ban_nginx_real_ip_from` are added automatically.

## Requirements

- Debian
- `ufw` is installed and active, if `fail2ban_banaction` is `ufw` (default). The role fails otherwise, see `fail2ban_ufw_check`. ufw needs at least one own rule (e.g. allow ssh), because bans are inserted at position 1.
