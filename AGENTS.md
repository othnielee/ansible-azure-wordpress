# Repository Guidelines

Guidelines for agents working on this Ansible codebase.

Read [README.md](README.md) for what the playbooks do, how they are run, and how SSH keys are loaded for parallel runs.

## Architecture

The project provisions WordPress sites on Azure VMs in three stages, one playbook per stage, each applying one role:

**Azure Stage (`azure.yml` → `roles/azurevm/`)**: Runs on `localhost` against the Azure API through the `azure.azcollection` collection. Creates or deletes each VM in `vars/azure.yml` together with its virtual network, subnet, public IP, network security group, and network interface card.

**Server Stage (`server.yml` → `roles/server/`)**: Runs on every inventory host. Installs base packages, hardens `sshd` and `fail2ban`, secures MariaDB, sets nginx up as an HTTPS redirect and certbot webroot, and creates user accounts with SSH keys and passwordless sudo.

**WordPress Stage (`wordpress.yml` → `roles/wordpress/`)**: Runs on every inventory host. Installs PHP and WP-CLI, creates GoDaddy CNAME records, creates a database and WordPress install per site, issues Let's Encrypt certificates, writes an nginx site per domain, and reboots the server.

**Configuration (`vars/`)**: Each playbook loads its settings through `vars_files`: `vars/main.yml` for the connecting user and key, then `vars/azure.yml`, `vars/server.yml`, or `vars/wordpress.yml`. `ansible.cfg` points the inventory at `vars/hosts`. Inventory hosts are the VMs' public DNS names, `<vm name>.<location>.cloudapp.azure.com`.

**Entity Selection**: The `vms`, `servers`, and `sites` lists hold one entry per entity. An entry is acted on only when its `action` key is set: `provision` or `deprovision` for a VM, `provision` for a server or site. An entry with `action` absent or commented out is skipped. A server or site entry applies to a host when its `name` or `server` equals `ansible_hostname`, which on these VMs is the Azure VM name.

## Coding Conventions

- Gate every loop over `vms`, `servers`, or `sites` with the existing `when:` guard: `action is defined`, the matching `action` value, and for host-side work the `ansible_hostname` match. A loop without the guard acts on every entry, including the ones the owner has switched off
- Put per-entity work in its own task file and include it with `include_tasks` in a loop, as `provision.yml`, `provision-users.yml`, `install-wp.yml`, and `ssl-cert.yml` do
- Name the loop variable after the entity with `loop_control.loop_var` (`vm`, `server`, `user`, `site_info` rebound to `site`). Plain `item` is for flat lists of packages, paths, or services only
- Write multi-condition `when:` clauses and long `command:` invocations as `>` folded scalars, one condition or one flag per line
- Name tasks in sentence case with an imperative verb. In a per-VM task file, prefix the name with `"{{ vm.name }} : "` so the run output identifies the VM
- Use the short module names the roles already use (`apt`, `template`, `service`, `azure_rm_virtualmachine`). The Azure modules resolve through the `collections:` list in `azure.yml`
- Quote every templated value and every file mode: `"{{ vm.name }}"`, `mode: "0600"`
- Keep configuration files as Jinja templates in the role's `templates/` directory, named after the file they produce with a `.j2` suffix. `sshd_config.d` and `sudoers.d` drop-ins carry a numeric prefix (`100-`, `105-`) that sets their load order
- Set the owner, group, and mode explicitly on every file that holds keys, sudo rules, or `sshd` settings
- Restart or reload a service with an explicit `service` task after the tasks that change its configuration, as the roles do now. Introducing handlers is a structural change the owner decides
- Roles carry no `defaults/` or `vars/` directories. Every setting a role reads comes from the playbook's `vars_files`
- The target OS is Debian 12. Install packages with `apt`, and do not add branches for other distributions

## Coding Rules

1. **Stay focused on the specific issue being discussed.** Do not provide feedback on unrelated code, features, or theoretical concerns that aren't directly relevant to the issue at hand.

2. **Avoid perfectionism and bikeshedding on theoretical issues.** Recognize when the current implementation is good enough for its intended purpose rather than pursuing theoretical perfection.

3. **When editing code, make surgical changes directly related to the feature or issue.** Do not rewrite blocks of code for stylistic reasons. Only adjust code when there is a concrete functional gap to close — no stylistic or "nice to have" refactors.

4. **Do not jump straight into writing code when starting a new task.** First analyze the project, read the relevant playbooks, task files, and templates, understand the requirements thoroughly, and discuss the scope of work before beginning implementation. Only start coding immediately when given a straightforward, obvious command to execute specific work.

5. **Read the source files with the available tools before any analysis or work.** Do not rely on memory, assumptions, or assumed patterns without examining the implementation.

6. **Prefer stable, idiomatic patterns over clever solutions.** Choose boring but reliable approaches that are easy to understand and maintain, even if they require a bit more code. In Ansible this means favoring a purpose-built module over `command` or `shell`, plain task files over custom filters and plugins, and explicit `when:` guards over dense Jinja expressions.

7. **Build for the system's actual scale.** This project runs a handful of VMs from one operator's machine, each hosting a few WordPress sites. Build to that scale: no dynamic inventory, AWX, Vault servers, or multi-region machinery the project will not use, and no shortcuts that break when a VM hosts several sites.

8. **Prioritize readability and maintainability as primary concerns.** Write playbooks and templates that future operators can easily understand and modify, even if it means being more verbose.

9. **Use meaningful, human-readable names throughout the code.** Avoid terse or obscure abbreviations in variable names, loop variables, and task names in favor of names that clearly express purpose and intent.

10. **Always run `ansible-playbook --syntax-check` on every playbook a change touches before considering any work complete.** A change to a role is checked through the playbook that applies it.

11. **Never run a playbook against real hosts or the Azure subscription unless the owner asks.** Every playbook here acts on live infrastructure: `azure.yml` creates and deletes billed Azure resources, `server.yml` rewrites `sshd` and `sudoers` and can lock users out, and `wordpress.yml` writes public DNS records, requests rate-limited Let's Encrypt certificates, and reboots the server. `--check` mode still connects to those hosts and the Azure API, so it is a live run too. `--syntax-check` is the only run an agent starts on its own.

## Secrets and Configuration

The real configuration files, `vars/*.yml` and `vars/hosts`, are excluded by `.gitignore` and hold live credentials: database root and site passwords, WordPress admin passwords, the GoDaddy API key and secret, and SSH public keys. Read them when a task needs the actual configuration, but never copy their values into tracked files, commit messages, reviews, or chat replies. Refer to a setting by its key.

Each real file has a tracked `*.example.yml` (or `hosts.example`) with the same keys and `xxxx` placeholders. A change that adds, renames, or removes a key a role reads updates the matching example file in the same change.

## Verification

The project has no test suite and no linter configuration. Verification is static.

**Syntax Checks**: Run `ansible-playbook --syntax-check azure.yml`, `server.yml`, or `wordpress.yml` for each playbook whose roles or vars the change touches. A syntax check parses task files reached through static includes only, so a task file pulled in by `include_tasks` is not validated until it runs. Read a changed included file against the module documentation rather than counting a clean syntax check as proof.

**Rendering Templates**: A Jinja change can be checked without a live host by rendering the template locally with representative variables, for example with an `ansible localhost -m template` run that writes into a scratch directory.

**Completing the Work**: Work is complete when the checks that establish the change's intended behavior pass and `--syntax-check` passes for every affected playbook. A live run against the hosts or Azure is the owner's decision. State which parts of the change only a live run can confirm, such as a module's behavior against an existing resource or whether a rerun on a provisioned host is safe, and leave them to the owner.

**Reruns**: Not every task is idempotent. `mysql_secure_installation` answers its prompts through `expect` assuming an empty root password, and several `command` tasks call `wp` and `certbot` without `creates:` or `changed_when:`. Do not claim a change is safe to rerun on a provisioned host without reading the tasks it reaches.

## Computed Claims

This rule applies to all work: code, reviews, drafts, documentation, and analysis. If a statement involves a count, an enumeration, a sweep, a comparison, or any "all/every/none/only" claim, compute it with a scratch script (bash or python) — never assert it from reading, memory, or a prior record. Record the command and its output beside the claim, so a reviewer can re-run the receipt instead of re-deriving the fact.

A receipt whose informative result can be empty must print the size of the set it searched, in the same block — "N examined, M matched" — so a false clean is distinguishable from a true one. Derive that set from the tool (a diff, a file list, a query) rather than typing paths or symbol names into the command; a typo must fail loudly rather than return zero. When the claim quantifies over a set, the denominator is that set, not the number of matches.

## Code Review

When reviewing code, focus on correctness and maintainability rather than formatting nits. If everything holds up, say so plainly. State each finding in decisive, directive language with no hedging, giving its reason, the exact file and line, and a prescribed change. Separate required changes (defects already visible as wrong, which must be closed before shipping) from open risks (genuinely speculative concerns that only surface at runtime, which the reviewer records rather than accepts and which stay open until later evidence or direction closes them). A concern already visible is a required change, not an open risk. End with a clear verdict.

## Additional Guidelines

For how to run the playbooks and load SSH keys for parallel runs, see [README.md](README.md).
