# Ansible Environment Setup

<p align="justify">
   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ansible/ansible-original.svg" width="50" height="50"/>
</p>

Ansible roles that prepare a workstation: they keep the operating system up to date and install the tools I use day to day.

## 📑 Table of Contents

- [Roles](#-roles)
  - [Variables](#-variables)
- [Usage](#%EF%B8%8F-usage)
- [What Comes Next?](#-what-comes-next)

## 🧩 Roles

| Role | Description |
| ---- | ----------- |
| `update_os` | Refreshes the apt cache, runs a `dist` upgrade, removes orphaned packages, cleans the package cache and handles pending reboots |
| `install_base_packages` | Installs everyday packages from the distribution repositories (`git`, `python3-venv`, `tmux`, `jq`, `xclip`, `tree`, `unzip`, `bat`, `btop`, `vlc`, `yt-dlp`) |
| `install_zsh` | Installs Zsh, sets it as the default shell of the user running the playbook, makes it load `~/.profile`, so `~/.local/bin` stays in `PATH`, and downloads the `.zshrc` from the dotfiles repository into the home directory of the user Ansible connects as |
| `install_vim` | Installs Vim and downloads the `.vimrc` into the home directory of the user Ansible connects as |
| `install_nerd_fonts` | Installs the JetBrains Mono [Nerd Font](https://www.nerdfonts.com/) from its GitHub release, validated against its published checksum, into `~/.local/share/fonts/NerdFonts` and updates the font cache |
| `install_brave` | Installs the Brave browser from the official Brave release apt repository |
| `install_vscode` | Installs the latest stable Visual Studio Code: from the official `.deb` on Debian and Ubuntu, which also adds the Microsoft apt repository, and from the Microsoft yum repository on Fedora, so `update_os` keeps it up to date |
| `install_github_desktop` | Installs [GitHub Desktop](https://github.com/shiftkey/desktop) from the community Linux fork, since GitHub does not publish it for Linux |
| `install_java` | Installs the OpenJDK 25 JDK (`openjdk-25-jdk` on Debian and Ubuntu, `java-25-openjdk-devel` on Fedora) from the distribution repositories |
| `install_docker` | Installs Docker Engine, Buildx and Compose from the official Docker apt repository (the Ubuntu one on Ubuntu-based distributions, the Debian one otherwise), configures the `local` logging driver and grants Docker access to the listed users |
| `install_terraform` | Installs Terraform from the official HashiCorp apt repository |
| `install_vagrant` | Installs Vagrant from the official HashiCorp apt repository (the same one `install_terraform` uses) |
| `install_kubectl` | Installs the kubectl binary from the official Kubernetes release, validated against its published checksum |
| `install_kind` | Installs the latest kind binary from its GitHub releases, validated against its published checksum |
| `install_minikube` | Installs the latest minikube binary from its GitHub releases, validated against its published checksum |
| `install_latex` | Installs LaTeX from the distribution repositories (TeX Live base, recommended and extra packages, plain generic) and `latexmk` |
| `install_discord` | Installs the latest stable Discord from the official `.deb` (`.rpm` on Fedora); each run upgrades it when a newer version is available |
| `install_spotify` | Installs the Spotify client from the official Spotify apt repository |
| `install_steam` | Installs Steam from Valve's official `.deb`, enables 32-bit (i386) packages and installs the Steam libraries, so Steam does not ask for them on its first start |
| `install_opentabletdriver` | Installs OpenTabletDriver from its official `.deb` (with .NET 8 from Microsoft's repository on Debian, which does not ship it) or, on Fedora, from its `.rpm`, rebuilding the initramfs as its guide says; downloads `settings.json` from the dotfiles repository into `~/.config/OpenTabletDriver` and enables its systemd user service |

Each role loads `<distribution>.yaml` or, when it does not exist, `<os_family>.yaml` from its `tasks/` directory, following the `ansible_facts` values (e.g. `Fedora.yaml`, `Debian.yaml`). Debian 13 and distributions based on Ubuntu 24.04 or newer (Ubuntu, Linux Mint 22, Zorin OS 18, Pop!_OS 24.04) are currently supported. Older releases lack libraries that some applications require: Spotify, for example, needs glibc 2.39.

[Go back to the menu](#-table-of-contents)

### 🔧 Variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `update_os_cache_valid_time` | `3600` | Seconds the apt cache is considered valid |
| `update_os_upgrade_type` | `dist` | apt upgrade mode (`dist`, `full`, `safe`, `yes`) |
| `update_os_reboot_if_required` | `false` | Reboot the host when `/var/run/reboot-required` exists; otherwise only report it |
| `install_docker_log_max_size` | `10m` | Maximum size of each container log file (`local` logging driver) |
| `install_docker_log_max_file` | `"3"` | Number of rotated container log files kept |
| `install_docker_users` | `[]` | Users added to the `docker` group to run Docker without `sudo`. The group grants root-level privileges on the host |
| `install_kubectl_channel` | `stable` | Release channel: `stable` for the latest release, or `stable-1.XX` to stay on a minor version. kubectl must be within one minor version of the cluster |

[Go back to the menu](#-table-of-contents)

## ▶️ Usage

On a freshly installed system, run:

```sh
curl -fsSL https://raw.githubusercontent.com/thomaspalma1/ansible-environment-setup/main/install.sh | bash
```

If `curl` is not installed (Ubuntu Desktop ships `wget` instead), use:

```sh
wget -qO- https://raw.githubusercontent.com/thomaspalma1/ansible-environment-setup/main/install.sh | bash
```

[install.sh](install.sh) installs `pipx` and Git, installs Ansible with `pipx` as the [Ansible installation guide](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html) recommends, clones this repository into `~/ansible-environment-setup` and runs the playbook. It asks for the sudo password twice: once to install the packages and once for Ansible.

To run the playbook again later, from the repository:

```sh
cd ~/ansible-environment-setup
ansible-playbook playbook.yaml --ask-become-pass
```

[playbook.yaml](playbook.yaml) runs every role on the local machine and adds the current user to the `docker` group. The run is idempotent: if a task fails, fix the cause and run the same command again.

Every run is also appended to `ansible.log` in the repository root ([ansible.cfg](ansible.cfg) sets `log_path`), so you can check later what the playbook did. To list only the tasks that changed something:

```sh
grep -B1 'changed:' ansible.log
```

When it finishes, reboot the machine: this applies the upgraded packages, Zsh as the default shell and the `docker` group.

[Go back to the menu](#-table-of-contents)

## 🔮 What Comes Next?

- [ ] **Fedora support:** replicate the concept and structure applied to Debian. Each role gets a `Fedora.yaml`, loaded by the same task selection, that installs the same tools from their official sources, so a single `install.sh` run prepares a freshly installed Fedora. The tasks follow Fedora's own characteristics, such as `dnf` and RPM repositories in place of `apt` and `.deb` packages.
- [ ] **macOS support:** the same for macOS. Each role gets a `Darwin.yaml`, and `install.sh` prepares a new Mac in the same way. The tasks follow macOS's own characteristics, such as Homebrew in place of `apt`, Apple Silicon builds and macOS versions of Linux-only tools (Docker Desktop instead of Docker Engine).

[Go back to the menu](#-table-of-contents)
