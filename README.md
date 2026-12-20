# dotfiles
My personal system configuration, deployed by Ansible and Managed using GNU Stow

Supported distributions:
* Debian (`debian.yml`)
* Arch Linux (`arch.yml`)

## Requirements & Dependencies
* User able to use sudo (`sudo` group on Debian, `wheel` group on Arch)
* ansible
  * Debian: `sudo apt install ansible`
  * Arch: `sudo pacman -S ansible git` (the full `ansible` package, not
    `ansible-core`, since the `community.general` collection is required)

## Deployment
1. Run `./deploy` (if it asks for BECOME password it's your sudo password)
2. At the start it asks for your git user name and email; they can also be
   given up front: `./deploy -e git_user="Name" -e git_email="name@example.com"`

`./deploy` detects the distribution through `/etc/os-release` and runs the
matching playbook. A playbook can also be run directly, e.g.
`ansible-playbook arch.yml --ask-become-pass`.

## Layout
* `.ansible/` - Ansible files shared by all distributions (not stowed)
  * `vars.yml` - stow directories, directories/files to create, pipx packages
  * `tasks.yml` - distribution independent tasks (stow, git, suckless,
    neovim, ...)
* `debian.yml` / `arch.yml` - package installation and system setup for each
  distribution, then import the common tasks

### Arch notes
* Only the official repositories are used, never the AUR. Debian packages with
  no official Arch equivalent are skipped: `arc-theme` (GTK falls back to
  its built-in dark Adwaita theme), `ttf-mscorefonts-installer`, `codium`, `extrepo` and `gdebi`.
* `NetworkManager`, `cups` and `libvirtd` are enabled (Debian does this on
  install). Disable any other network manager (e.g. `systemd-networkd`,
  `dhcpcd`, `iwd`) before rebooting.
