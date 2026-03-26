# Ansible Role: Git

Installs Git, a distributed version control system, on Ubuntu and RedHat family systems using system packages. Provides configuration templates for system-wide and per-user git configuration.

## Requirements

- Ansible 2.10 or higher
- Supported OS: Ubuntu, Debian, RedHat/CentOS, Fedora

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

### Package Installation

    git_packages:
      - git

### System-wide Configuration

    git_system_config_enable: true
    git_system_config:
      core:
        autocrlf: input
        excludesfile: ~/.gitignore_global
      color:
        ui: auto
      pull:
        rebase: false
      init:
        defaultBranch: main

### Per-user Configuration

    git_users: []

Example user configuration:

    git_users:
      - username: alice
        gitconfig:
          user:
            name: "Alice Smith"
            email: "alice@example.com"
          core:
            editor: vim
      - username: bob
        gitconfig:
          user:
            name: "Bob Johnson"
            email: "bob@example.com"
          core:
            autocrlf: true

## Dependencies

None.

## Example Playbook

    - hosts: servers
      become: true
      roles:
        - role: git
          git_system_config:
            core:
              autocrlf: input
            init:
              defaultBranch: main
          git_users:
            - username: alice
              gitconfig:
                user:
                  name: "Alice Smith"
                  email: "alice@example.com"

## License

MIT

## Author Information

This role was created as part of the ansible-wsl project.
