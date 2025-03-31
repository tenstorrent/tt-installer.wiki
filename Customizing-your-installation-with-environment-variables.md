If you'd like to customize your installation beyond what is normally available in the script, or just run the script without needing to make choices interactively, you can set a variety of parameters using environment variables. Below is a list of available parameters.

WARNING: Improper use of these features can break the installer. Only set these if you know what you are doing!

## Boolean Flags

These flags enable or disable specific behaviors of the installer. Set to `0` to enable or `1` to disable.

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `TT_NON_INTERACTIVE` | Enables non-interactive mode when set to 0 | 1 (interactive) |
| `TT_AUTO_REBOOT` | Automatically reboot after installation when set to 0 | 1 (no auto-reboot) |
| `TT_CONTAINER_MODE` | Enable container mode (skips both KMD and HugePages) when set to 0 | 1 (disabled) |
| `TT_SKIP_INSTALL_KMD` | Skip kernel module driver installation when set to 0 | 1 (install KMD) |
| `TT_SKIP_INSTALL_HUGEPAGES` | Skip HugePages setup when set to 0 | 1 (setup HugePages) |

## Installation Parameters

These parameters control versions and locations for components of the installation.

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `TT_KMD_VERSION` | Kernel module driver version to install | Latest from GitHub |
| `TT_FW_VERSION` | Firmware version to install | Latest from GitHub |
| `TT_SYSTOOLS_VERSION` | System tools version to install | Latest (currently 1.1-5_all) |
| `TT_PYTHON_CHOICE` | Python installation method:<br>1 = Use active venv<br>2 = Create new venv<br>3 = Use system python<br>4 = Use pipx (not available on Ubuntu 20.04) | 2 (new venv) |
| `TT_NEW_VENV_LOCATION` | Location for new Python virtual environment, if desired | `$XDG_DATA_HOME` or `$HOME/.tenstorrent-venv` |

## Example Usage
To install without prompting the user, using a new venv at `/home/janet/venv`, and then restart:
```bash
TT_NON_INTERACTIVE=0 TT_NEW_VENV_LOCATION="/home/janet/venv" TT_AUTO_REBOOT=0 \
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/tenstorrent/tt-installer/refs/heads/main/install.sh)"
```

To install in container mode (skipping KMD and HugePages installation):
```bash
TT_CONTAINER_MODE=0 \
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/tenstorrent/tt-installer/refs/heads/main/install.sh)"
```

## Repository URLs

The script uses the following repositories:
- KMD: https://github.com/tenstorrent/tt-kmd.git
- Firmware: https://github.com/tenstorrent/tt-firmware.git
- System Tools: https://github.com/tenstorrent/tt-system-tools.git
- TT-Flash: https://github.com/tenstorrent/tt-flash.git
- TT-SMI: https://github.com/tenstorrent/tt-smi.git