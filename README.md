# Development Environment Setup Ansible Scripts

Ansible playbooks for setting up new Ubuntu/macOS machines with my preferred development environment.

## Requirements

- Ansible 2.12+
- `community.general` collection (`ansible-galaxy collection install community.general`)
- `sshpass` (only needed for first-run bootstrap: `brew install hudochenkov/sshpass/sshpass`)

## Setup

1. Copy the variables template and fill in your values:
   ```bash
   cp variables/variables.base.yml variables/variables.yml
   ```

2. Create an inventory file:
   ```bash
   mkdir -p inventory
   cat > inventory/hosts <<EOF
   [servers]
   10.0.0.28

   [servers:vars]
   ansible_ssh_private_key_file=~/.ssh/id_ed25519
   EOF
   ```

## Usage

### First run (bootstrap)

On a fresh machine where your SSH key isn't yet on the remote host, use `--ask-pass` to authenticate with a password. The playbook will copy your SSH public key (defined by `ssh_key_path` in variables) to the remote host's `authorized_keys`:

```bash
ansible-playbook -i inventory/hosts playbooks/dev-setup.yml --ask-pass --ask-become-pass
```

After this, key-based SSH works and you can drop `--ask-pass` from future runs.

### Subsequent runs

```bash
ansible-playbook -i inventory/hosts playbooks/dev-setup.yml --ask-become-pass
```

### Run specific parts using tags

```bash
# Only set up Docker
ansible-playbook -i inventory/hosts playbooks/dev-setup.yml --tags docker --ask-become-pass

# Only set up shell (Fish, Fisher, Tide)
ansible-playbook -i inventory/hosts playbooks/dev-setup.yml --tags shell --ask-become-pass

# Only copy SSH keys
ansible-playbook -i inventory/hosts playbooks/dev-setup.yml --tags ssh --ask-pass
```

Available tags: `ssh`, `packages`, `homebrew`, `python`, `rust`, `shell`, `fisher`, `tide`, `node`, `dotfiles`, `docker`

### Update dependencies

```bash
ansible-playbook -i inventory/hosts playbooks/update-dependencies.yml --ask-become-pass
```

## Playbooks

### dev-setup.yml

Sets up a complete development environment:

- Copies SSH public key to the remote host
- Installs system packages (apt/homebrew)
- Installs Homebrew (cross-platform package manager)
- Installs Neovim, Fish shell, Lazygit, Zoxide, fzf
- Installs Rust, Node.js, Python/pip
- Configures Fish as default shell with plugins (Fisher, Tide, Bass, NVM)
- Loads [dotfiles](https://github.com/campbell-rehu/dotfiles)
- Installs and configures Docker

### update-dependencies.yml

Updates all dev environment dependencies:

- Updates apt packages
- Updates dotfiles (git pull + setup)
- Updates Homebrew and all Homebrew packages
- Updates Node.js
- Updates Fisher plugins
