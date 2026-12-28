# Development Environment Setup Ansible Scripts

Ansible playbooks for setting up new Ubuntu/macOS machines with my preferred development environment, and for keeping existing machines and their Docker containers up to date.

| I want to... | Command |
| --- | --- |
| Check that machines are reachable | `ansible all -m ping` |
| Preview updates | `ansible-playbook playbooks/update.yml --check` |
| Update everything | `ansible-playbook playbooks/update.yml` |
| Update containers only | `ansible-playbook playbooks/update.yml --tags containers` |
| Set up a new machine | `ansible-playbook playbooks/dev-setup.yml --limit <name> --ask-pass --ask-become-pass` |

Run all commands from the repo root, so that `ansible.cfg` is picked up. `<name>` is the machine's name in `inventory/hosts`, such as `pi`.

## First-time setup (on the machine you run Ansible from)

You need ansible-core 2.16+. `sshpass` is only needed for `--ask-pass` (`brew install hudochenkov/sshpass/sshpass`).

1. Install the Ansible collections into this repo:
   ```bash
   ansible-galaxy collection install -r requirements.yml -p ./collections
   ```

2. Create your inventory, then add your machines to the groups that apply:
   ```bash
   cp inventory/hosts.example inventory/hosts
   ```

   | Group | What `update.yml` does |
   | --- | --- |
   | any | System packages |
   | `proxmox` | System packages with a full upgrade, and a separate reboot switch |
   | `docker` | Also updates containers |
   | `dev` | Also updates Homebrew, dotfiles, Node.js and Fisher |

3. For `dev-setup.yml` only, copy the variables template and fill in your username, paths and SSH public key (no passwords go in this file):
   ```bash
   cp variables/variables.base.yml variables/variables.yml
   ```

4. Check the result:
   ```bash
   ansible-inventory --graph   # machines and their groups
   ansible all -m ping         # can Ansible connect?
   ```

`inventory/hosts`, `inventory/host_vars/` and `variables/variables.yml` are ignored by git.

## Updating machines

Preview first, then run it:

```bash
ansible-playbook playbooks/update.yml --check --limit <name>
ansible-playbook playbooks/update.yml --limit <name>
```

`--check` changes nothing. It doesn't preview dotfiles, Node.js or Fisher updates, which show as skipped.

### Choose which machines

```bash
ansible-playbook playbooks/update.yml                    # all machines
ansible-playbook playbooks/update.yml --limit pi         # one machine
ansible-playbook playbooks/update.yml --limit pi,nas     # several machines
ansible-playbook playbooks/update.yml --limit docker     # one group
```

### Choose what to update

```bash
ansible-playbook playbooks/update.yml --tags packages
ansible-playbook playbooks/update.yml --tags containers
ansible-playbook playbooks/update.yml --tags homebrew,node
ansible-playbook playbooks/update.yml --skip-tags containers
```

Available tags: `packages`, `reboot`, `containers`, `homebrew`, `dotfiles`, `node`, `shell`, `fisher`

### Reboots

The playbook tells you when a machine needs a reboot, but only reboots if you ask:

```bash
# Update, then reboot machines that need it
ansible-playbook playbooks/update.yml -e allow_reboot=true

# Only reboot machines that need it, without updating
ansible-playbook playbooks/update.yml --tags reboot -e allow_reboot=true
```

Proxmox nodes need their own switch, because rebooting one also takes down its VMs and containers. Do them one at a time:

```bash
ansible-playbook playbooks/update.yml --limit pve1 --tags reboot -e allow_proxmox_reboot=true
```

### Containers

1. Add the machine to the `docker` group in `inventory/hosts`.
2. List its Compose project folders in `inventory/host_vars/<name>.yml`:
   ```yaml
   compose_projects:
     - /opt/stacks/media
     - /opt/stacks/monitoring
   ```
3. Run the update:
   ```bash
   ansible-playbook playbooks/update.yml --tags containers --limit <name>
   ```

Good to know:

- The SSH user must be able to run `docker` without sudo.
- Use absolute paths without a trailing slash. Projects started with custom `-p` or `-f` options aren't supported.
- Listed projects are started if they are stopped.
- Pinned image tags stay on that version until you edit the Compose file.
- Running containers that aren't covered are reported, not updated.
- Unused untagged images are removed afterwards.
- If a project has containers that exit by design, set `compose_wait: false` in the same file. Other settings are in `playbooks/group_vars/all.yml`.

## Setting up a new machine

`dev-setup.yml` runs on **every** machine in the inventory unless you use `--limit`.

```bash
# First run: log in with a password. This copies your SSH public key
# (ssh_key_path in variables.yml) to the machine.
ansible-playbook playbooks/dev-setup.yml --limit <name> --ask-pass --ask-become-pass

# Later runs use the SSH key
ansible-playbook playbooks/dev-setup.yml --limit <name> --ask-become-pass

# Run one part only
ansible-playbook playbooks/dev-setup.yml --limit <name> --tags docker --ask-become-pass
ansible-playbook playbooks/dev-setup.yml --limit <name> --tags ssh --ask-pass
```

Available tags: `ssh`, `packages`, `homebrew`, `python`, `rust`, `shell`, `fisher`, `tide`, `node`, `dotfiles`, `docker`

### Private dotfiles

A private dotfiles repo needs a read-only deploy key on each `dev` machine. On the machine:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_dotfiles -N "" -C dotfiles
printf '\nHost github-dotfiles\n  HostName github.com\n  User git\n  IdentityFile ~/.ssh/id_ed25519_dotfiles\n  IdentitiesOnly yes\n  StrictHostKeyChecking accept-new\n' >> ~/.ssh/config
```

Then on this computer, add its public key to GitHub (without `--allow-write`, so it stays read-only):

```bash
ssh <name> cat .ssh/id_ed25519_dotfiles.pub | gh repo deploy-key add - -R campbell-rehu/dotfiles --title <name>
```

Back on the machine, use the key for the dotfiles:

```bash
# Already cloned
git -C ~/dev/dotfiles remote set-url origin git@github-dotfiles:campbell-rehu/dotfiles.git

# New machine: clone before running dev-setup.yml, then run ./install.sh in the folder
git clone git@github-dotfiles:campbell-rehu/dotfiles.git ~/dev/dotfiles
```

If the dotfiles are somewhere other than `~/dev/dotfiles`, set `dotfiles_dir` in `inventory/host_vars/<name>.yml`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Failed to import packaging`, or a warning about `packaging` | Install it into the Python shown by `ansible --version`: `<that python> -m pip install packaging` |
| `Missing sudo password` | Add `--ask-become-pass` |
| `UNREACHABLE` | Check the machine is on, and that its address and SSH key in `inventory/hosts` are right |
| `couldn't resolve module/action 'community.docker...'` | Run the collection install from the setup steps, and run commands from the repo root |
| `could not read Username for 'https://github.com'` | The dotfiles repo is private and the machine has no GitHub login. [Give it read-only access](#private-dotfiles), or add `--skip-tags dotfiles` |
| `Not possible to fast-forward` in the dotfiles step | The dotfiles history was rewritten. If the machine has no local changes worth keeping, run `git fetch && git reset --hard origin/main` in its dotfiles folder |
| Not sure why a task failed | Add `-v` (or `-vvv` for SSH detail) |

## Playbooks

### dev-setup.yml

Sets up a complete development environment. The system package and Docker install steps currently support Ubuntu and macOS; they are skipped on other systems, including Debian and Raspberry Pi OS.

- Copies SSH public key to the remote host
- Installs system packages (apt/homebrew)
- Installs Homebrew (cross-platform package manager)
- Installs Neovim, Fish shell, Lazygit, Zoxide, fzf
- Installs Rust, Node.js, Python/pip
- Configures Fish as default shell with plugins (Fisher, Tide, Bass, NVM)
- Loads [dotfiles](https://github.com/campbell-rehu/dotfiles)
- Installs and configures Docker

### update.yml

Updates existing machines. Unreachable machines are skipped; a failed system or container update stops the run before it reaches more machines.

- All machines: upgrades apt packages and reports if a reboot is needed (one machine at a time)
- `proxmox` group: the same, but with a full upgrade (`apt_upgrade: dist`) and only rebooted with `allow_proxmox_reboot`
- `docker` group: pulls images, recreates changed services and removes dangling images (one machine at a time)
- `dev` group: updates dotfiles, Homebrew packages, Node.js and Fisher plugins, skipping tools that aren't installed
