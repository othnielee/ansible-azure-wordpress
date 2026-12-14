# Ansible Playbooks for Azure WordPress
Ansible playbooks for deploying WordPress sites on Azure Cloud VMs.

## Playbooks
The project uses three playbooks, run in this order:
- `azure.yml` creates or deletes the Azure VMs and their network resources
- `server.yml` sets up a new VM: base packages, SSH and fail2ban hardening, MariaDB, nginx, and user accounts
- `wordpress.yml` installs PHP and WP-CLI and creates each WordPress site with its DNS record and SSL certificate

## Prerequisites
- Ansible
- The Azure collection and its Python requirements:
  ```
  ansible-galaxy collection install azure.azcollection
  pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt
  ```
- Azure credentials from `az login` or `~/.azure/credentials`
- A GoDaddy API key and secret for the domain the sites live under

## Configuration
All config files are stored in the `vars` folder off the project root. The real files are excluded from git because they hold passwords and API keys. Create each file from its example:

```
cp vars/main.example.yml vars/main.yml
cp vars/azure.example.yml vars/azure.yml
cp vars/server.example.yml vars/server.yml
cp vars/wordpress.example.yml vars/wordpress.yml
cp vars/hosts.example vars/hosts
```

`ansible.cfg` points the inventory at `vars/hosts`.

### Selecting What Runs
The `vms` list in `vars/azure.yml`, the `servers` list in `vars/server.yml`, and the `sites` list in `vars/wordpress.yml` hold one entry per VM, server, or site. A playbook acts on an entry only when its `action` key is set:

| List | `action` values |
|---|---|
| `vms` | `provision` creates the VM, `deprovision` deletes it |
| `servers` | `provision` |
| `sites` | `provision` |

Playbooks skip any entry with `action` missing or commented out. Set `action` on the entries to run, then comment `action` out again once the run finishes.

A `servers` entry applies to the host whose hostname matches its `name`, and a `sites` entry to the host matching its `server`. On these VMs the hostname is the Azure VM name, so both keys hold a VM name such as `web-wp-01`.

### Site Names
A site `name` must be 4 to 20 characters long, contain only lowercase letters, numbers, and underscores, and have no consecutive underscores. The `name` prefixes the site's database and database user, and names the site directory under `wp.base_dir`. A bad name fails the run partway through, after the DNS records have been written.

## Usage

### Provision Azure VMs
Run the following command to provision (or deprovision) Azure VMs.

```
ansible-playbook azure.yml
```

Each new VM gets the public DNS name `<vm name>.<location>.cloudapp.azure.com`. Add that name to `vars/hosts` before running the next playbooks. Nothing updates the inventory automatically.

Deprovisioning deletes the VM along with its disk, network interface, security group, public IP, and virtual network.

### Provision Servers
Run the following command to provision core services and user accounts.

```
ansible-playbook server.yml
```

Run `server.yml` once per new server. Rerunning `server.yml` against a provisioned server fails at the MariaDB step, which expects an empty root password. To add a package to running servers, install it directly:

```
ansible all -b -m apt -a "name=<package> state=present"
```

### Provision WordPress Sites
Run the following command to create WordPress sites.

```
ansible-playbook wordpress.yml
```

`wordpress.yml` acts on live systems:
- It writes a CNAME record on GoDaddy for each site, pointing at the server's public DNS name.
- It requests a Let's Encrypt certificate for each site. Let's Encrypt rate-limits repeated requests for the same domain, so avoid running `wordpress.yml` repeatedly against the same sites.
- It **reboots each server** at the end of the run, after `server_reboot_delay` seconds.

## Working with SSH Keys
When targeting multiple hosts in parallel, Ansible can fail to handle an SSH key passphrase. Load the private key into an SSH agent to cache the passphrase so Ansible can use the key without prompting again.

Run the following commands in the terminal before running the Ansible playbook:

```
eval "$(ssh-agent -s)"
ssh-add /path/to/your/private/key
```
