# Ansible Playbooks for Azure WordPress
Ansible playbooks for deploying WordPress sites on Azure Cloud VMs.

## Playbooks
The project uses three playbooks:
- azure.yml
- server.yml
- wordpress.yml

### Provision Azure VMs
Run the following command to provision (or deprovision) Azure VMs.

```ansible-playbook azure.yml```

### Provision Servers
Run the following command to provision core services and user accounts.

```ansible-playbook server.yml```

### Provision WordPress Sites
Run the following command to create WordPress sites.

```ansible-playbook wordpress.yml```

## Configuration
All config files are stored in the `vars` folder off the project root. Example configs are provided for each file.

## Working with SSH Keys
When targeting multiple hosts in parallel, Ansible might not properly handle the SSH key passphrase, which is required to decrypt the private key. To overcome this, we can load the SSH private key into an SSH agent, which caches the passphrase and allows Ansible to use the key without requiring the passphrase each time.

Run the following commands in the terminal before running the Ansible playbook:

```
eval "$(ssh-agent -s)"
ssh-add /path/to/your/private/key
```
