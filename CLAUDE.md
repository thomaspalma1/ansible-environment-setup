## What this is

Ansible roles that set up the user's own computer right after a fresh OS install.

`install.sh` is meant to be run with `curl ... | bash`. It does these steps:

1. Installs pipx and Git with apt or dnf, whichever the system has. If it has neither, the script stops with an error.
2. Installs `ansible-core` with pipx.
3. Clones the repo into `~/ansible-environment-setup`.
4. Installs the collections listed in `requirements.yaml`.
5. Runs `playbook.yaml` with `--ask-become-pass </dev/tty`.

**How the playbook is used: it runs once on a fresh install, and runs again only right after a failed run.** It is not used to keep the machine up to date over time; the system's own updates do that. Make every design choice with this in mind:

- Do what the vendor's official install docs say, exactly as written: same key paths, file names and commands.
- Don't add code for problems that only appear after a machine has been in use for a long time, such as a vendor replacing its repository key.

## Commands

```sh
ansible-galaxy collection install -r requirements.yaml
ansible-playbook playbook.yaml --syntax-check          # the only automatic check
ansible-playbook playbook.yaml --ask-become-pass       # real run (changes this machine)
grep -B1 'changed:' ansible.log                        # what the last runs changed
```

- `ansible.cfg` adds the output of every run to `./ansible.log` (ignored by Git).
- Roles have no tags. To run only one role, write a temporary playbook outside the repo. Copy `hosts: localhost`, `connection: local` and `ansible_python_interpreter: /usr/bin/python3` from `playbook.yaml`, and list only that role.
- Running the playbook on the development machine changes that machine. Test in environments you can throw away instead:
  - Quick checks: Debian 13 and Ubuntu 24.04 containers (`docker run --rm`).
  - Full runs: Vagrant VMs (for example `bento/debian-13`).
  - To test Fedora 45, run Ansible inside the Fedora container or VM. Fedora 45 has Python 3.15, which needs ansible-core 2.22 or newer, and ansible-core 2.22 needs Python 3.13 or newer on the machine that runs Ansible.
  - A second run must report `changed=0`.

## Architecture

**One task file per OS.** In every role, `tasks/main.yaml` does only one thing: it finds the task file for the current OS and runs it. It uses `include_tasks` with a `first_found` lookup, which looks first for `<ansible_facts.distribution>.yaml` and then for `<ansible_facts.os_family>.yaml`. This means:

- `Debian.yaml` also runs on Ubuntu, Linux Mint, Zorin OS and Pop!_OS, because they are all in the Debian family.
- `Fedora.yaml` is found by the distribution name.
- If a role has no file for the current OS, `first_found` fails and the run stops.

**Which systems work.**

- Supported: Debian 13, and Ubuntu 24.04 or newer together with the distros based on it (Linux Mint, Zorin OS, Pop!_OS).
- Older versions don't have some libraries that apps need (for example, Spotify needs glibc 2.39).
- Fedora is a work in progress. Run `ls roles/*/tasks/Fedora.yaml` to see which roles already have it. `install.sh` already works on Fedora (with dnf), but the run stops at the first role that has no `Fedora.yaml`.

**Debian and the distros based on Ubuntu.** Distros based on Ubuntu have their own release names (Linux Mint 22 is `zena`), and vendor repos don't know these names. So the roles do this:

1. Read `UBUNTU_CODENAME` from `/etc/os-release`, with `shell: . /etc/os-release && echo "${UBUNTU_CODENAME:-}"`.
2. If it has a value, use it as the repo suite.
3. If it is empty, use `ansible_facts['distribution_release']` as the suite.

Docker has one repo for Ubuntu and another for Debian, so the Docker role also uses this value to pick the repo: the Ubuntu one when `UBUNTU_CODENAME` has a value, the Debian one when it is empty.

Never use `distribution_release` alone as an apt suite. Don't assume tools like `gpg` are installed: a minimal install may not have them.

**Install patterns that repeat.** For a new role, copy the existing role that uses the same pattern:

- *Vendor apt repo* (docker, terraform, vagrant, brave, spotify): download the key with `get_url` to the keyring path given in the vendor's docs. Then add the repo with `deb822_repository`, using `signed_by`, and `architectures` taken from `dpkg --print-architecture`. Install `python3-debian` first, because `deb822_repository` needs it. `install_terraform` and `install_vagrant` both define the `hashicorp` repo: keep the two definitions the same, or each role will overwrite the other's file.
- *Binary or archive from a release page* (kubectl, kind, minikube, nerd_fonts): `get_url` with `checksum: "sha256:<URL of the published checksum file>"`. The checksum verifies the file, and it also skips the download when the file is already there. Add `until`, `retries: 3` and `delay: 10` so the download is retried after a network error.
- *`.deb` file from a URL* (vscode, discord, steam, github_desktop, opentabletdriver): `apt: deb: <url>`, with the same retry settings.
- *Dotfiles* (`.zshrc`, `.vimrc`, OpenTabletDriver `settings.json`): `get_url` from `github.com/thomaspalma1/dotfiles` with `force: true`, `backup: true` and `become: false`.

**Root access and the user's home.**

- Set `become` on each task that needs it, never on the whole play.
- Tasks that change files in the user's home use `become: false` and `~` paths.
- The play uses `/usr/bin/python3`, because the Python inside the pipx-installed Ansible doesn't have `python3-apt` or `python3-debian`.
- In `playbook.yaml`, `install_docker_users` defaults to the user who runs the playbook.

## Conventions

- YAML files always end in `.yaml`, never `.yml`, even when copying examples from docs.
- Every variable starts with the role name (for example `install_docker_*`). This includes `register` results and `set_fact` variables. Values that the user may want to change go in `defaults/main.yaml`.
- `command` and `shell` tasks that only read information set `changed_when: false`.
- Comments explain *why* a task exists, or why it is different between OSes.
- When a role or variable changes, update the Roles and Variables tables in the README, and the list of roles in `playbook.yaml`.
- Never add Claude as a co-author of anything, and never credit Claude in any other way. This means no `Co-Authored-By` lines and no "Generated with Claude" notes, in commits, pull requests or files.

## Choices made on purpose (ask before changing them)

- `yt-dlp` comes from the distro package in `install_base_packages`, even though that version is old on Debian and Ubuntu.
- The playbook installs the JetBrains Mono Nerd Font but doesn't set it as the font of any terminal. The user does that by hand.
- `install_vagrant` installs only Vagrant. VirtualBox, the program Vagrant uses to run the VMs, is left for later.
