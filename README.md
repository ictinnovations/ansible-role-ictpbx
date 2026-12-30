# Ansible Role: ICTPBX Community Edition

[![CI](https://github.com/ictinnovations/ansible-role-ictpbx/actions/workflows/ci.yml/badge.svg)](https://github.com/ictinnovations/ansible-role-ictpbx/actions/workflows/ci.yml)
[![Ansible Galaxy](https://img.shields.io/badge/galaxy-tahiralmas.ictpbx-blue.svg)](https://galaxy.ansible.com/ui/standalone/roles/tahiralmas/ictpbx/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Developed by [ICT Innovations](https://ictinnovations.com/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=ansible-role-ictpbx)** · [All our open source projects](https://ictinnovations.com/projects/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=ansible-role-ictpbx)

Installs [ICTPBX Community Edition](https://github.com/ictinnovations/ictpbx-community-edition), an open source multi-tenant IP PBX, on a fresh Rocky Linux or CentOS Stream server.

One play gives you a working softswitch: FreeSWITCH for media and signalling, FusionPBX for the switch configuration, ICTCore for the REST API, and an Angular web GUI in front of all of it. Optional Let's Encrypt certificate included.

The role drives the release installers that ship with ICTPBX rather than reimplementing them, so what Ansible builds and what the project documents stay the same thing. It adds the parts a shell script can't give you: preflight checks that fail before anything is touched, a pinned release, and a marker so a second run doesn't rebuild a working PBX.

## What gets installed

| Component | Version | Role |
|-----------|---------|------|
| FreeSWITCH | 1.10.12 | SIP, RTP, WebRTC, media |
| FusionPBX | 5.5.7 | switch configuration and dialplan |
| ICTCore | pinned release | REST API and provisioning backend |
| ICTPBX GUI | pinned release | Angular tenant and admin interface |
| Apache + PHP | 8.3 | web tier |
| MariaDB | 10.11 | ICTCore database |
| PostgreSQL | 16 | FusionPBX database |
| memcached | distro | session and cache store |

## Requirements

- Rocky Linux 8 or 9, or CentOS Stream 8 or 9, x86_64
- A clean server. This role expects to own the box, and it will configure Apache, both databases and firewalld.
- 4 GB RAM minimum. The Angular build asks Node for a 3 GB heap.
- 20 GB free on `/`
- Root, so run the play with `become: true`
- Ansible 2.14 or newer

Give it 30 to 60 minutes on a first run, depending on how fast your mirror is.

## Installation

```bash
ansible-galaxy role install tahiralmas.ictpbx
```

Or pin it in `requirements.yml`:

```yaml
roles:
  - name: tahiralmas.ictpbx
    version: v1.0.1
```

## Usage

The smallest useful play. Keep the passwords in a vault, not in the file.

```yaml
- hosts: pbx
  become: true
  roles:
    - role: tahiralmas.ictpbx
      vars:
        ictpbx_mariadb_root_password: "{{ vault_mariadb_root }}"
        ictpbx_mariadb_ictfax_password: "{{ vault_mariadb_ictfax }}"
        ictpbx_pg_fusionpbx_password: "{{ vault_pg_fusionpbx }}"
        ictpbx_admin_password: "{{ vault_ictcore_admin }}"
```

With a domain name and HTTPS:

```yaml
- hosts: pbx
  become: true
  roles:
    - role: tahiralmas.ictpbx
      vars:
        ictpbx_domain: pbx.example.com
        ictpbx_tls_email: admin@example.com
        ictpbx_public_host: pbx.example.com
        ictpbx_mariadb_root_password: "{{ vault_mariadb_root }}"
        ictpbx_mariadb_ictfax_password: "{{ vault_mariadb_ictfax }}"
        ictpbx_pg_fusionpbx_password: "{{ vault_pg_fusionpbx }}"
        ictpbx_admin_password: "{{ vault_ictcore_admin }}"
```

Point the DNS record at the server before you run this. Certbot validates over port 80, so it fails if the name doesn't resolve yet.

## Role variables

### Required

| Variable | Description |
|----------|-------------|
| `ictpbx_mariadb_root_password` | MariaDB root password |
| `ictpbx_mariadb_ictfax_password` | Password for the `ictfax` MariaDB user |
| `ictpbx_pg_fusionpbx_password` | Password for the `fusionpbx` PostgreSQL user |
| `ictpbx_admin_password` | Password for `admin@ictcore.org`, the GUI super admin |

All four have empty defaults and the role stops in preflight if any is blank.

### Networking and TLS

| Variable | Default | Description |
|----------|---------|-------------|
| `ictpbx_public_host` | `""` | Hostname or IP that phones and browsers use. Empty means the first non-loopback address, which is the wrong answer behind NAT. |
| `ictpbx_domain` | `""` | Set it to request a Let's Encrypt certificate and switch the vhost to HTTPS. |
| `ictpbx_tls_email` | `""` | Registration address for Let's Encrypt. Required when `ictpbx_domain` is set. |

### Release and behaviour

| Variable | Default | Description |
|----------|---------|-------------|
| `ictpbx_release_tag` | `v1.2.0` | Git tag to install. Pin it. |
| `ictpbx_force_reinstall` | `false` | Run the installers again even when the release is already recorded. |
| `ictpbx_install_node18` | `true` | Replace Node 19 or newer with Node 18 LTS, which is what Angular 13 builds against. |
| `ictpbx_check_resources` | `true` | Set to `false` to skip the memory and disk assertions. |
| `ictpbx_backend_timeout` | `5400` | Seconds allowed for the backend installer. |
| `ictpbx_frontend_timeout` | `3600` | Seconds allowed for the frontend installer. |

### Branding and mail

| Variable | Default | Description |
|----------|---------|-------------|
| `ictpbx_company_name` | `ICTPBX` | Company name in the GUI |
| `ictpbx_site_title` | `ICTPBX` | Browser title |
| `ictpbx_smtp_from` | `""` | Set this to turn on outbound mail. The other SMTP variables are ignored while it's empty. |
| `ictpbx_smtp_host` | `""` | SMTP relay host |
| `ictpbx_smtp_port` | `""` | SMTP port, usually 587 |
| `ictpbx_smtp_user` | `""` | SMTP username |
| `ictpbx_smtp_password` | `""` | SMTP password |

The full list with comments is in [`defaults/main.yml`](defaults/main.yml).

## After the run

The play prints nothing sensitive, so collect the details yourself:

- GUI: `https://<your host>/`
- REST API: `https://<your host>/api`
- Super admin: `admin@ictcore.org` with the password you passed in
- Seeded end user: `user@ictcore.org` / `helloUser`. Change it or delete it on day one.

Installer logs stay on the target at `/tmp/ictcore-ce-install.log` and `/tmp/ictpbx-ce-install.log`. Read those first when something fails, because the role deliberately hides installer output to keep passwords out of your Ansible log.

## Ports

The role lets the installers manage firewalld. When firewalld isn't running, open these in your cloud panel:

| Port | Protocol | Use |
|------|----------|-----|
| 80, 443 | TCP | GUI and API |
| 5080 | UDP and TCP | SIP |
| 7443 | TCP | WebRTC over secure websockets |
| 16384-32768 | UDP | RTP media |

## Idempotency

After a clean run the role writes `/usr/ictcore/.ansible-role-ictpbx-installed` with the release tag. Later runs read that file and skip straight past the installers, so putting this role in a play that runs on a schedule won't rebuild a live PBX. Change `ictpbx_release_tag` or set `ictpbx_force_reinstall: true` when you actually want it to run again.

The upstream backend installer also detects a finished install on its own and exits without changing anything, so the marker is a speed optimisation rather than the only guard.

## Things worth knowing

- **SELinux.** The installers don't write policy for the Apache to ICTCore proxy. If the GUI answers with 502, set SELinux to permissive and retry. The role prints a warning when it finds SELinux enforcing.
- **NAT.** Set `ictpbx_public_host` to the public address on any cloud instance. FreeSWITCH writes it into the WebRTC directory and ICTCore writes it into the JWT issuer, and phones fail in confusing ways when it's wrong.
- **Passwords in env.** The role hands secrets to the installers through the process environment and marks those tasks `no_log`. On Linux only root can read another process's environment, and the play already runs as root.
- **Not for an existing server.** This installs and configures Apache, MariaDB, PostgreSQL and firewalld with its own opinions. Give it a dedicated host.

## Related projects

- [ICTPBX Community Edition](https://github.com/ictinnovations/ictpbx-community-edition) and [the GUI](https://github.com/ictinnovations/ictpbx-community-edition-gui)
- [ICTCore](https://github.com/ictinnovations/ictcore), the unified communications framework underneath
- [pbx-mcp](https://github.com/ictinnovations/pbx-mcp), an MCP server that lets AI assistants inspect a live Asterisk or FreeSWITCH box
- [freeswitch-esl-node](https://github.com/ictinnovations/freeswitch-esl-node), a dependency-free FreeSWITCH Event Socket client
- [n8n-nodes-ictcore](https://github.com/ictinnovations/n8n-nodes-ictcore), the ICTCore node for n8n workflows
- [ICTCore REST API on Postman](https://www.postman.com/tahiralmas/ict-innovations-apis/overview)

## License

MIT for this role. ICTPBX Community Edition itself ships under MPL 2.0.

## Author

[Tahir Almas](https://github.com/tahiralmas), [ICT Innovations](https://www.ictinnovations.com). Commercial support and the enterprise edition live at [ictpbx.com](https://ictpbx.com).
