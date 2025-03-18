If you'd like to customize your installation beyond what is normally available in the script, you can set a a variety of parameters using environment variables. Below is a list of available parameters:

WARNING: Improper use of these features can break the installer. Only set these if you know what you are doing!

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `TT_NON_INTERACTIVE` | Enables non-interactive mode when set to 0 | 1 (interactive) |
| `TT_KMD_VERSION` | Kernel module driver version to install | Latest from GitHub |
| `TT_FW_VERSION` | Firmware version to install | Latest from GitHub |
| `TT_SYSTOOLS_VERSION` | System tools version to install | "1.1-5_all" |
| `TT_PYTHON_CHOICE` | Python installation method:<br>1 = Use active venv<br>2 = Create new venv<br>3 = Use system level<br>4 = Use pipx (not available on Ubuntu 20.04) | 2 (new venv) |
| `TT_NEW_VENV_LOCATION` | Location for new Python virtual environment, if desired | `$XDG_DATA_HOME` or `$HOME/.tenstorrent-venv` |
| `TT_AUTO_REBOOT` | Automatically reboot after installation when set to 0 | 1 (no auto-reboot) |

## Repository URLs

The script uses the following repositories:
- KMD: https://github.com/tenstorrent/tt-kmd.git
- Firmware: https://github.com/tenstorrent/tt-firmware.git
- System Tools: https://github.com/tenstorrent/tt-system-tools.git
- TT-Flash: https://github.com/tenstorrent/tt-flash.git
- TT-SMI: https://github.com/tenstorrent/tt-smi.git