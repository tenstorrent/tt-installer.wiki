If you'd like to customize your installation beyond what is normally available in the script, or just run the script without needing to make choices interactively, you can set a variety of parameters using environment variables. Below is a list of available parameters.

WARNING: Improper use of these features can break the installer. Only set these if you know what you are doing!

There are three kinds of parameters you can set:
1. [Boolean Parameters](#boolean-parameters) enable or disable features
2. [String Parameters](#string-parameters) control versions, choices, or file locations
3. [Modes](#modes) affect other parameters when activated

## Boolean Parameters

These flags enable or disable specific behaviors of the installer. Set to `0` to enable or `1` to disable.

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `TT_SKIP_INSTALL_KMD` | Skip kernel module driver installation when set to 0 | 1 (install KMD) |
| `TT_SKIP_INSTALL_HUGEPAGES` | Skip HugePages setup when set to 0 | 1 (setup HugePages) |
| `TT_SKIP_UPDATE_FIRMWARE` | Skip installing TT-flash and updating firmware when set to 0 | 1 (install TT-flash and update firmware) |
| `TT_SKIP_INSTALL_PODMAN` | Skip installing Podman to the host system when set to 0.<br>_Warning: Skipping Podman install and attempting to install Metalium will cause the script to fail if Podman is not already installed!_ | 1 (install Podman) | 
| `TT_SKIP_INSTALL_METALIUM_CONTAINER` | Skip pulling the Metalium container and creating the wrapper script| 1 (pull the container)  |

## String Parameters

These parameters control versions and locations for components of the installation.

| Parameter | Description | Default Value | Example Formatting |
|-----------|-------------|---------------|-------------------|
| `TT_KMD_VERSION` | Kernel module driver version to install | Latest from GitHub | `1.34` |
| `TT_FW_VERSION` | Firmware version to install | Latest from GitHub | `18.3.0` |
| `TT_SYSTOOLS_VERSION` | System tools version to install | Latest from GitHub | `1.3.1` |
| `TT_SMI_VERSION` | tt-smi version to install | Latest from GitHub | `v3.0.17` or `main` |
| `TT_FLASH_VERSION` | tt-flash version to install | Latest from GitHub | `v3.3.2` or `main` |
| `TT_PYTHON_CHOICE` | Python installation method:<br>1 = Use active venv<br>2 = Create new venv<br>3 = Use system python<br>4 = Use pipx (not available on Ubuntu 20.04) | 2 (new venv) | `3` |
| `TT_NEW_VENV_LOCATION` | Location for new Python virtual environment, if TT_PYTHON_CHOICE is 2 | `$XDG_DATA_HOME` or `$HOME/.tenstorrent-venv` | `/opt/tt-venv` |
| `TT_REBOOT_OPTION` | Reboot behavior:<br>1 = Ask the user<br>2 = Never reboot<br>3 = Always reboot| 1 (Ask the user) | `2` |
| `TT_METALIUM_IMAGE_URL` | Container registry URL for tt-metalium image | `ghcr.io/tenstorrent/tt-metal/tt-metalium-ubuntu-22.04-release-amd64` | `registry.example.com/tt-metal/tt-metalium` |
| `TT_METALIUM_IMAGE_TAG` | Tag for tt-metalium image | `latest-rc` | `latest-rc` or image SHA |

## Modes
| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `TT_MODE_NON_INTERACTIVE` | Enable non-interactive mode (do not prompt user) | 1 (interactive) |
| `TT_MODE_CONTAINER` | Enable container mode (skip both KMD and HugePages) | 1 (disabled) |

## Example Usage
To install without prompting the user, using a new venv at `/home/janet/venv`, and then restart:
```bash
TT_MODE_NON_INTERACTIVE=0 TT_NEW_VENV_LOCATION="/home/janet/venv" TT_REBOOT_OPTION=3 \
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/tenstorrent/tt-installer/refs/heads/main/install.sh)"
```

To install in container mode (skipping KMD and HugePages installation) and install firmware version `80.15.0.0`:
```bash
TT_MODE_CONTAINER=0 TT_FW_VERSION="80.15.0.0" \
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/tenstorrent/tt-installer/refs/heads/main/install.sh)"
```

## Repository URLs

The script uses the following repositories:
- KMD: https://github.com/tenstorrent/tt-kmd.git
- Firmware: https://github.com/tenstorrent/tt-firmware.git
- System Tools: https://github.com/tenstorrent/tt-system-tools.git
- TT-Flash: https://github.com/tenstorrent/tt-flash.git
- TT-SMI: https://github.com/tenstorrent/tt-smi.git
- TT-Metalium: https://github.com/tenstorrent/tt-metal.git