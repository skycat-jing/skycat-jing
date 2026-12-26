# Hi, I'm skycat-jing

I build small, dependency-free Python tools for static security review: linters that read a config file and point at the line that is risky. Everything below runs on the Python standard library and ships with unit tests.

## Featured

| Project | What it does |
| --- | --- |
| [repocontext](https://github.com/skycat-jing/repocontext) | Pack a repository into one token-estimated context file for LLMs, with `.gitignore` filtering and secret redaction. |
| [prompt-spec](https://github.com/skycat-jing/prompt-spec) | Regression tests for LLM prompts: check recorded outputs against `contains`, `regex`, `json_keys` and token/latency limits. |
| [git-scribe](https://github.com/skycat-jing/git-scribe) | Turn Conventional Commits into grouped release notes and a `CHANGELOG.md` section. |

## Static review tools

| Tool | Reviews |
| --- | --- |
| [tfplanvet](https://github.com/skycat-jing/tfplanvet) | Terraform plan JSON: destructive changes, public ingress, wildcard IAM, unencrypted storage, secrets in the plan. |
| [nginxvet](https://github.com/skycat-jing/nginxvet) | nginx config: weak TLS, missing security headers, alias traversal, autoindex. |
| [pgvet](https://github.com/skycat-jing/pgvet) | PostgreSQL `pg_hba.conf` / `postgresql.conf`: trust rules, cleartext passwords, disabled SSL. |
| [authkeyvet](https://github.com/skycat-jing/authkeyvet) | SSH `authorized_keys`: weak key types, wildcard `from=`, unrestricted forwarding. |
| [pamvet](https://github.com/skycat-jing/pamvet) | `/etc/pam.d` stacks: `pam_permit` in auth, `nullok`, weak hashes, missing lockout. |
| [sudovet](https://github.com/skycat-jing/sudovet) | sudoers: passwordless ALL, wildcard commands, shell escapes. |
| [sshlint](https://github.com/skycat-jing/sshlint) | OpenSSH client and server configuration. |
| [iamlens](https://github.com/skycat-jing/iamlens) | AWS IAM policy documents: over-broad grants. |
| [cspaudit](https://github.com/skycat-jing/cspaudit) | Content-Security-Policy headers. |
| [migratevet](https://github.com/skycat-jing/migratevet) | SQL migrations: destructive statements, locking DDL, broad grants. |
| [shellvet](https://github.com/skycat-jing/shellvet) | Shell scripts: piped installers, `eval`, risky `rm`, unquoted variables. |
| [lockvet](https://github.com/skycat-jing/lockvet) | Python requirements files: pinning, direct URLs, index overrides, hashes. |
| [sysctlaudit](https://github.com/skycat-jing/sysctlaudit) | sysctl settings in files or live dumps. |
| [unitvet](https://github.com/skycat-jing/unitvet) | systemd service units: sandboxing, privilege, restart policy, hardening score. |
| [zonelint](https://github.com/skycat-jing/zonelint) | DNS zone files: SOA/NS sanity, CNAME rules, dangling targets. |
| [sbomdiff](https://github.com/skycat-jing/sbomdiff) | Compare two CycloneDX SBOMs for composition drift. |
| [workflow-guard](https://github.com/skycat-jing/workflow-guard) | GitHub Actions workflow hazards. |
| [dockerfile-check](https://github.com/skycat-jing/dockerfile-check) | Dockerfile hardening. |
| [secret-sentry](https://github.com/skycat-jing/secret-sentry) | Local secret scanner with redacted findings. |
| [redisvet](https://github.com/skycat-jing/redisvet) | Redis `redis.conf` and ACL files: world bind, no password, default `nopass` user, dangerous commands. |
| [mysqlvet](https://github.com/skycat-jing/mysqlvet) | MySQL/MariaDB `my.cnf` and SQL grants: open bind, `skip-grant-tables`, `ALL PRIVILEGES ON *.*`, remote root. |
| [apachevet](https://github.com/skycat-jing/apachevet) | Apache httpd config: open forward proxy, public `.ht*` / document root, directory listing, old TLS. |
| [secret-sweep](https://github.com/skycat-jing/secret-sweep) | Repository secret scan: likely credentials flagged by path, line and rule, with values redacted. |

## Also

- [flaky-ledger](https://github.com/skycat-jing/flaky-ledger) — find tests that fail intermittently from JUnit XML history.
- [portwarden](https://github.com/skycat-jing/portwarden) — which listening ports are reachable from off a Linux host.
- [jsonl-triage](https://github.com/skycat-jing/jsonl-triage) — sort and filter JSONL events into a UTC CSV timeline.
- [har-header-audit](https://github.com/skycat-jing/har-header-audit) — check security headers and cookies in a HAR capture.
- [envkey-diff](https://github.com/skycat-jing/envkey-diff) — compare `.env` files without printing values.
- [cronsplain](https://github.com/skycat-jing/cronsplain) — explain cron expressions in plain words and catch crontab mistakes.
