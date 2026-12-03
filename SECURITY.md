# Security Policy

## Reporting a vulnerability

Found a vulnerability in zabbix-ansible-automation-platform? Please use GitHub **private vulnerability reporting**: [Report a vulnerability](https://github.com/tsleite/zabbix-ansible-automation-platform/security/advisories/new). Alternatively, email **tsleite26@proton.me** with the subject "Security zabbix-ansible-automation-platform".

- **Do not open a public issue** with details before a fix is available.
- Include your Zabbix version, steps to reproduce and the impact you observed.
- Do not include tokens, passwords, hostnames or any real data. Use test data.

You will get a first response within 7 days. Fixes are published in this repository, and reporters are credited if they wish.

## Supported versions

Only the latest version on the `main` branch receives fixes.

## Secure usage

- Use a **read-only AAP service account** and a least-privilege Zabbix **API token**.
- Keep `/etc/aap2zabbix.env` root-only (`chmod 600`); never commit it.
- Keep `VERIFY_TLS=true` in production.
- Playbook output is sent to Zabbix as-is: avoid printing secrets in playbooks (`no_log: true`).
