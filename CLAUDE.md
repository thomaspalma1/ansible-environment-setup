## What this is

Ansible roles that provision the user's own freshly installed workstation. `install.sh` (meant for `curl ... | bash`) installs pipx and Git with apt or dnf (picked by which one exists, and exits with an error if neither does), installs `ansible-core` with pipx, clones the repo into `~/ansible-environment-setup`, installs the collections in `requirements.yaml` and runs `playbook.yaml` with `--ask-become-pass </dev/tty`.

The intended use: **run once on a fresh install, and rerun only right after a failure**. It is not used for long-term maintenance; the system's own upgrades handle that. Judge designs against that scenario. Follow the vendor's official install docs literally (documented key paths, file names, commands) and avoid extra structure that only pays off on long-lived hosts (e.g. handling vendor key rotation).

## Commands

```sh
ansible-galaxy collection install -r requirements.yaml
ansible-playbook playbook.yaml --syntax-check          # only automated check available
ansible-playbook playbook.yaml --ask-become-pass       # real run (changes the local machine)
grep -B1 'changed:' ansible.log                        # what the last runs changed
```

- No ansible-lint/yamllint config is committed, and `.github/workflows/ansible_environment_setup.yaml` is an empty TODO stub.
- `ansible.cfg` appends every run to `./ansible.log` (gitignored).
- Roles have no tags. To exercise a single role, use a throwaway playbook outside the repo that keeps the same `hosts: localhost`, `connection: local` and `ansible_python_interpreter: /usr/bin/python3` as `playbook.yaml` and lists only that role.
- Running the playbook on the dev machine modifies it. Test in disposable environments instead: Debian 13 and Ubuntu 24.04 containers (`docker run --rm`) for quick checks, Vagrant VMs (e.g. `bento/debian-13`) for full runs. A rerun must report `changed=0`.

## Architecture

**Per-OS dispatch.** Every role's `tasks/main.yaml` is only a dispatcher. It uses `include_tasks` with a `first_found` lookup over `<ansible_facts.distribution>.yaml`, then `<ansible_facts.os_family>.yaml`. So `Debian.yaml` also covers Ubuntu, Linux Mint, Zorin OS and Pop!_OS, and `Fedora.yaml` is picked by distribution name. If a role has no matching file, `first_found` fails the run. Planned-but-unimplemented OSes get a stub with a `## Todo` comment listing the steps and an `ansible.builtin.fail` task (see `roles/install_docker/tasks/Fedora.yaml`, `roles/*/tasks/Darwin.yaml`).

**Platform status.** Debian 13 and Ubuntu 24.04+ derivatives are supported. Older releases lack libraries some apps need (e.g. Spotify needs glibc 2.39). Fedora is in progress: check `ls roles/*/tasks/Fedora.yaml` for coverage. `install.sh` already handles Fedora (dnf), but the run stops at the first role without a `Fedora.yaml`. Fedora 45 needs ansible-core 2.22+. macOS (`Darwin.yaml`, Homebrew) is planned. The README's "What Comes Next?" section describes both.

**Debian vs Ubuntu derivatives.** Derivatives have their own codenames (Mint 22 is `zena`) that vendor repos don't know. Roles read `UBUNTU_CODENAME` from `/etc/os-release` (via `shell: . /etc/os-release && echo "${UBUNTU_CODENAME:-}"`). If it is set, they use it as the repo suite, and for Docker they also pick the Ubuntu repo. Otherwise they use the Debian repo and `ansible_facts['distribution_release']`. Never use `distribution_release` alone as an apt suite. Don't assume tools like `gpg` exist on minimal installs.

**Recurring install patterns** (copy the existing role that matches):
- *Vendor apt repo* (docker, terraform, vagrant, brave, spotify): download the key with `get_url` to the documented keyring path, then `deb822_repository` with `signed_by`, `architectures` from `dpkg --print-architecture`, and `python3-debian` as a prerequisite. `install_terraform` and `install_vagrant` both define the `hashicorp` repo, so keep the two definitions identical or each role rewrites the other's file.
- *Release binary/archive* (kubectl, kind, minikube, nerd_fonts): `get_url` with `checksum: "sha256:<url of the published checksum file>"`, which validates the file and skips re-downloads, plus `until/retries: 3/delay: 10`.
- *Direct `.deb`* (vscode, discord, steam, github_desktop, opentabletdriver): `apt: deb: <url>` with the same retry block.
- *Dotfiles* (`.zshrc`, `.vimrc`, OpenTabletDriver `settings.json`): `get_url` from `github.com/thomaspalma1/dotfiles` with `force: true` and `backup: true`, `become: false`.

**Privilege and user context.** `become` is set per task, never at play level. Tasks that touch the user's home use `become: false` and `~` paths. The play runs with `/usr/bin/python3` because the pipx-installed Ansible's own Python lacks `python3-apt`/`python3-debian`. `install_docker_users` defaults to the connecting user in `playbook.yaml`.

## Conventions

- YAML files always use `.yaml`, never `.yml`, even when adapting docs examples.
- Every variable, including `register` results and `set_fact`s, is prefixed with the role name (`install_docker_*`). Tunables go in `defaults/main.yaml`.
- `command`/`shell` tasks that only read state set `changed_when: false`. Comments explain *why* a task exists or differs between OSes.
- When a role or variable changes, update the README's Roles and Variables tables and the role order in `playbook.yaml`.
- Commits: Conventional Commits, `type(scope): subject`, with an optional body of `- ` bullets (see `git log`). Debian and Fedora tasks go in separate commits (`feat(debian): ...`, `feat(fedora): ...`), and README changes in their own `docs:` commit. Do not add `Co-Authored-By` trailers or any other Claude attribution.

## Deliberate choices (don't "fix" without asking)

- `yt-dlp` comes from the distro package in `install_base_packages`, even though it is old on Debian/Ubuntu.
- The playbook installs the JetBrains Mono Nerd Font but does not configure any terminal's font; the user sets it by hand.
- `install_vagrant` installs Vagrant only. The VirtualBox provider is deferred.
