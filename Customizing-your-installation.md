tt-installer supports command-line arguments for easy customization.

**WARNING:** Improper use of these features can break the installer. Only set these if you know what you are doing!

## Getting Started
You must download the script to use arguments:
```bash
curl -fsSL https://github.com/tenstorrent/tt-installer/releases/latest/download/install.sh -O
chmod +x install.sh
./install.sh --help
```

## Quick Reference

To see all available options:
```bash
./install.sh --help
```

## Argument Categories

There are several types of parameters you can set:
1. [Boolean Arguments](#boolean-arguments) enable or disable features
2. [String Arguments](#string-arguments) control versions, choices, or file locations
3. [Mode Arguments](#mode-arguments) affect other parameters when activated

## Boolean Arguments

These flags enable or disable specific behaviors of the installer. Use `--argument-name` to enable or `--no-argument-name` to disable.

| Argument | Description | Default |
|----------|-------------|---------|
| `--install-kmd` / `--no-install-kmd` | Kernel-Mode-Driver installation | enabled |
| `--install-hugepages` / `--no-install-hugepages` | Configure HugePages | enabled |
| `--install-podman` / `--no-install-podman` | Install Podman | enabled |
| `--install-metalium-container` / `--no-install-metalium-container` | Download and install Metalium container | enabled |
| `--install-metalium-models-container` / `--no-install-metalium-models-container` | Download and install Metalium Models container | enabled |
| `--install-tt-flash` / `--no-install-tt-flash` | Install tt-flash | enabled |
| `--install-sfpi` / `--no-install-sfpi` | Install SFPI | enabled |
| `--install-tt-topology` / `--no-install-tt-topology` | Install tt-topology | disabled |

## String Arguments

These parameters control versions and locations for components of the installation.

| Argument | Description | Default Value | Example |
|----------|-------------|---------------|---------|
| `--python-choice` | Python setup strategy: `active-venv`, `new-venv`, `system-python`, `pipx` | `new-venv` | `--python-choice=system-python` |
| `--reboot-option` | Reboot policy after install: `ask`, `never`, `always` | `ask` | `--reboot-option=always` |
| `--new-venv-location` | Path for new Python virtual environment | `$HOME/.tenstorrent-venv` | `--new-venv-location=/opt/tt-venv` |
| `--update-firmware` | Update TT device firmware: `on`, `off`, `force` | `on` | `--update-firmware=off` |
| `--github-token` | Token for GitHub API access (see [Software versions are empty or null](https://github.com/tenstorrent/tt-installer/wiki/Common-Problems#software-versions-are-empty-or-null)) | Empty | `--github-token=github_pat_...` |

### Version Arguments

| Argument | Description | Default | Example |
|----------|-------------|---------|---------|
| `--kmd-version` | Specific version of TT-KMD to install | Latest from GitHub | `--kmd-version=1.34` |
| `--fw-version` | Specific version of firmware to install | Latest from GitHub | `--fw-version=18.3.0` |
| `--systools-version` | Specific version of system tools to install | Latest from GitHub | `--systools-version=1.3.1` |
| `--smi-version` | Specific version of tt-smi to install | Latest from GitHub | `--smi-version=v3.0.17` |
| `--flash-version` | Specific version of tt-flash to install | Latest from GitHub | `--flash-version=v3.3.2` |
| `--topology-version` | Specific version of tt-topology to install | Latest from GitHub | `--flash-version=v1.2.11` |
| `--sfpi-version` | Specific version of SFPI to install | Latest from GitHub | `--sfpi-version=v6.15.0` |

### Metalium Container Arguments

| Argument | Description | Default | Example |
|----------|-------------|---------|---------|
| `--metalium-image-url` | Container registry URL for tt-metalium image | `ghcr.io/tenstorrent/tt-metal/tt-metalium-ubuntu-22.04-release-amd64` | `--metalium-image-url=registry.example.com/tt-metal/tt-metalium` |
| `--metalium-image-tag` | Tag for tt-metalium image | `latest-rc` | `--metalium-image-tag=v1.2.3` |
| `--podman-metalium-script-dir` | Directory where the helper wrapper will be written | `$HOME/.local/bin` | `--podman-metalium-script-dir=/usr/local/bin` |
| `--podman-metalium-script-name` | Name of the helper wrapper script | `tt-metalium` | `--podman-metalium-script-name=metalium` |

## Mode Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--mode-non-interactive` / `--no-mode-non-interactive` | Enable non-interactive mode (no user prompts) | disabled |
| `--mode-container` / `--no-mode-container` | Enable container mode (skips KMD and HugePages, never reboots) | disabled |

## Example Usage

### Basic Examples

Install without prompting the user:
```bash
./install.sh --mode-non-interactive
```

Install without prompting the user and automatically reboot:
```bash
./install.sh --mode-non-interactive --reboot-option=always
```

Skip KMD and HugePages installation:
```bash
./install.sh --no-install-kmd --no-install-hugepages
```

### Advanced Examples

Install in container mode (skipping KMD and HugePages installation) and install firmware version `80.15.0.0`:
```bash
./install.sh --mode-container --fw-version=80.15.0.0
```

Install using system Python with specific versions:
```bash
./install.sh --python-choice=system-python --kmd-version=1.34 --fw-version=18.3.0
```

Install without Podman/Metalium and with custom venv location /home/janet/venv:
```bash
./install.sh --no-install-podman --no-install-metalium-container --new-venv-location=/home/janet/venv
```

## Using Environment Variables

While arguments are the preferred way of customizing the installation, you can also use environment variables. If both an environment variable and command-line argument are provided, the environment variable takes precedence.

### Environment Variable Mapping

| Environment Variable | Command-Line Argument | Notes |
|---------------------|----------------------|-------|
| `TT_MODE_NON_INTERACTIVE=true` | `--mode-non-interactive` | Use "true", "0", or "on" to enable |
| `TT_MODE_CONTAINER=true` | `--mode-container` | Use "true", "0", or "on" to enable |
| `TT_INSTALL_KMD=false` | `--no-install-kmd` | Use "false" or "off" to disable |
| `TT_INSTALL_HUGEPAGES=false` | `--no-install-hugepages` | Use "false" or "off" to disable |
| `TT_INSTALL_PODMAN=false` | `--no-install-podman` | Use "false" or "off" to disable |
| `TT_INSTALL_METALIUM_CONTAINER=false` | `--no-install-metalium-container` | Use "false" or "off" to disable |
| `TT_UPDATE_FIRMWARE=false` | `--no-update-firmware` | Use "false" or "off" to disable |
| `TT_PYTHON_CHOICE=system-python` | `--python-choice=system-python` | Direct mapping |
| `TT_REBOOT_OPTION=always` | `--reboot-option=always` | Direct mapping |
| `TT_KMD_VERSION=1.34` | `--kmd-version=1.34` | Direct mapping |
| `TT_FW_VERSION=18.3.0` | `--fw-version=18.3.0` | Direct mapping |
| `TT_NEW_VENV_LOCATION=/path` | `--new-venv-location=/path` | Direct mapping |

## Repository URLs

The script uses the following repositories:
- KMD: https://github.com/tenstorrent/tt-kmd.git
- Firmware: https://github.com/tenstorrent/tt-firmware.git
- System Tools: https://github.com/tenstorrent/tt-system-tools.git
- TT-Flash: https://github.com/tenstorrent/tt-flash.git
- TT-SMI: https://github.com/tenstorrent/tt-smi.git
- TT-Metalium: https://github.com/tenstorrent/tt-metal.git