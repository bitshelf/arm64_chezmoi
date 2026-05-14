# Chezmoi configuration for MYD-LR3576 Debian boards

Managed by [chezmoi](https://chezmoi.io/), targeting ARM64 Linux devices.

## How to use

### On a new device

```bash
# Install chezmoi
sh -c "$(curl -fsLS https://get.chezmoi.io)"

# Apply this configuration
chezmoi init --apply <repo-url>
```

### Add or remove packages

Edit `.chezmoidata/packages.yaml`:

```yaml
apt:
  - ser2net

github_releases:
  - repo: bitshelf/serial-relay
    deb_pattern: serial-relay-static_{version}_{arch}.deb
  - repo: bitshelf/upgrade_tool
    deb_pattern: upgrade_tool-static_{version}_{arch}.deb
```

Then run `chezmoi apply`.

### How it works

- `run_install-packages.sh.tmpl` executes on every `chezmoi apply`
- Reads `.chezmoidata/packages.yaml` for the package list
- Installs missing apt packages via `sudo apt-get install`
- Downloads and installs the **latest** `.deb` from each GitHub release
- Deploys configuration files to `/etc/`
