# Ansible Role: pbc

Installs [Proxmox Backup Client](https://pbs.proxmox.com/docs/backup-client.html) from the official
Proxmox repository, deploys a script that backs up selected directories to a Proxmox Backup Server and,
optionally, schedules it with cron.

## Supported platforms

| Distribution             | Installed package              |
|--------------------------|--------------------------------|
| Debian 13 (trixie)       | `proxmox-backup-client`        |
| Ubuntu 26.04 (resolute)  | `proxmox-backup-client`        |
| Ubuntu 24.04 (noble)     | `proxmox-backup-client-static` |

Ubuntu 24.04 lacks a library the regular package needs, so the statically linked build is used there.
The role stops with an error on any other release.

Tested with Proxmox Backup Client and Server 4.2.

## Requirements

- ansible-core 2.18 or later. For Ubuntu 26.04 hosts 2.20 or later is recommended, as older versions do not
  officially support its Python 3.14.
- Root privileges on the managed host. The role uses `become` where it needs them.
- A Proxmox Backup Server with a datastore and a user or API token holding the `DatastoreBackup` role
  on it. The role does not configure the server.

## Installation

```sh
ansible-galaxy role install klemens-starybrat.pbc
```

## Role Variables

Required:

| Variable     | Description                                                         |
|--------------|---------------------------------------------------------------------|
| `pbc_host`   | Host name or IP address of the server.                              |
| `pbc_user`   | User (`backup@pbs`) or API token (`backup@pbs!token`).              |
| `pbc_secret` | Password or token secret. Keep it in Ansible Vault or similar.      |

Optional:

| Variable              | Default                             | Description                                             |
|-----------------------|-------------------------------------|---------------------------------------------------------|
| `pbc_fingerprint`     | `""`                                | SHA-256 fingerprint of the server certificate. Needed if the certificate is self-signed, which it is on a default server installation. |
| `pbc_store`           | `Store`                             | Datastore name.                                         |
| `pbc_archives`        | `/etc`, `/var/log` and `/home`      | Directories to back up, see below.                      |
| `pbc_secret_file`     | `/root/.pbcsecret`                  | Where the secret is stored on the managed host.         |
| `pbc_package`         | see [Supported platforms](#supported-platforms) | Package to install.                         |
| `pbc_crontab`         | `false`                             | Schedule the backup. Setting it back to `false` does not remove an existing schedule. |
| `pbc_crontab_weekday` | `"*"`                               | Cron day of week.                                       |
| `pbc_crontab_hour`    | `"4"`                               | Cron hour.                                              |
| `pbc_crontab_minute`  | `"0"`                               | Cron minute.                                            |
| `pbc_crontab_mail_errors` | `false`                         | Have cron email the output of a failed backup to root. Needs a working mail setup on the managed host. |

Each item of `pbc_archives` has a `name`, which becomes the archive name, and a `path`:

```yaml
pbc_archives:
  - name: etc
    path: /etc
  - name: www
    path: /var/www
```

A backup does not descend into other file systems mounted below `path`. List them as separate archives.

## Dependencies

None

## Example Playbook

```yaml
- hosts: servers
  roles:
    - role: klemens-starybrat.pbc
      vars:
        pbc_host: pbs.example.com
        pbc_user: backup@pbs!ansible
        pbc_secret: "{{ vault_pbc_secret }}"
        pbc_fingerprint: 64:d3:ff:3a:50:38:53:5a:9b:f7:50:...:ab:fe
        pbc_store: main
        pbc_crontab: true
        pbc_crontab_hour: "2"
```

To run a backup by hand, execute `/root/bin/pbc.sh` as root on the managed host.

The output of scheduled backups, errors included, goes to the system log instead of being emailed by cron.
To read it, run `journalctl -t pbc`. With `pbc_crontab_mail_errors`, the output of a failed backup is emailed
as well.

## Upgrading from versions before 1.0.0

- Debian 12 and Ubuntu releases older than 24.04 are no longer supported.
- `pbc_host`, `pbc_user` and `pbc_secret` no longer have placeholder defaults.
- The old bookworm repository is replaced with the trixie one. The old key in
  `/etc/apt/trusted.gpg.d/proxmox-release-bookworm.gpg` is left in place because other Proxmox packages may
  use it. Remove it if nothing else on the host does.

## Testing

The Molecule scenario starts a real Proxmox Backup Server in a container, applies the role to every
supported platform, runs the backup, restores it and compares the result with the source. It needs Docker
and rsync:

```sh
pip install -r https://raw.githubusercontent.com/klemens-starybrat/ansible-role-ci/main/requirements.txt
molecule test
```

## License

MIT

## Author Information

This role was created in 2024 by [Klemens Starybrat](https://github.com/klemens-starybrat).
