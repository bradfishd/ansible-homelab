# Ansible Home lab

Home Lab for practicing Ansible automation while studying for the RHCE. Everything here runs against real VMs on my own Proxmox server.

## Lab setup
- **Hypervisor:** Proxmox VE (i9-9900K, 32 GB RAM)
- **Control node:** Rocky Linux 10 VM running ansible-core and ansible-navigator
- **Managed nodes:** three Rocky Linux 10 VMs
    - `node1`, `node2`: webservers
    - `node3`: dbservers
- **Execution:** playbooks run with `ansible-navigator` inside a container execution environment
- **Version control:** self-hosted Forgejo, mirrored here

## Repository layout
| Path | Purpose |
|------|---------|
| `ansible.cfg` | Project settings: inventory, remote user, privilege escalation |
| `ansible-navigator.yml` | Navigator settings: execution environment image, stdout mode |
| `inventory` | Hosts grouped by environment (dev/test/prod) and role (webservers/dbservers) |
| `collections/requirements.yml` | Required collections (ansible.posix, community.general) |
| `vars/` | Variable files used by playbooks |
| `templates/` | Jinja2 templates |

## Playbooks
- `bootstrap.yml`: prepares fresh nodes by creating an `ansible` service account with SSH key authentication and passwordless sudo (validated with `visudo` before it is applied)
- `webserver.yml`: installs and enables Apache, opens HTTP in firewalld, deploys an index page built from host facts, and hardens the server banner with a handler that restarts Apache only when the config changes
- `users.yml`: creates groups and users from a variable file, placing each user only on the hosts that match their role
- `hosts.yml`: manages `/etc/hosts` entries across the lab
- `packages.yml`: installs a baseline set of packages
- `repository.yml`: configures package repositories
- `selinux.yml`: manages SELinux settings
- `vaultuser.yml`: adds a user using a vault protected password
- `storage.yml`: creates an LVM volume on each node's spare disk, formats it as XFS, and mounts it persistently at `/data`

## Skills practiced
Inventories and groups, privilege escalation, idempotent modules, loops and conditionals, facts, Jinja2 templates, handlers, collections, and execution environments.

## Next up
- LVM storage management
- Roles and Ansible Galaxy
- Timed practice exams

