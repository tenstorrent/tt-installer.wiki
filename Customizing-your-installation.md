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
| `--install-metalium-container` / `--no-install-metalium-container` | Download and install Metalium container | enabled |
| `--install-metalium-models-container` / `--no-install-metalium-models-container` | Download and install Metalium Models container | disabled |
| `--install-forge-container` / `--no-install-forge-container` | Download and install Forge (tt-xla) container | disabled |
| `--install-tt-flash` / `--no-install-tt-flash` | Install tt-flash | enabled |
| `--install-tt-smi` / `--no-install-tt-smi` | Install tt-smi | enabled |
| `--install-sfpi` / `--no-install-sfpi` | Install SFPI | enabled |
| `--install-tt-topology` / `--no-install-tt-topology` | Install tt-topology (Wormhole only) | disabled |
| `--install-inference-server` / `--no-install-inference-server` | Install tt-inference-server | enabled |
| `--install-studio` / `--no-install-studio` | Install tt-studio | enabled |

## String Arguments

These parameters control versions and locations for components of the installation.

| Argument | Description | Default Value | Example |
|----------|-------------|---------------|---------|
| `--install-container-runtime` | Container runtime to install: `podman`, `docker`, `no` | `docker` | `--install-container-runtime=podman` |
| `--python-choice` | Python setup strategy: `active-venv`, `new-venv`, `system-python`, `pipx` | `new-venv` | `--python-choice=system-python` |
| `--reboot-option` | Reboot policy after install: `ask`, `never`, `always` | `ask` | `--reboot-option=always` |
| `--new-venv-location` | Path for new Python virtual environment | `$HOME/.tenstorrent-venv` | `--new-venv-location=/opt/tt-venv` |
| `--update-firmware` | Update TT device firmware: `on`, `off`, `force` | `on` | `--update-firmware=off` |
| `--use-uv` / `--no-use-uv` | Use uv instead of pip for Python package installation | disabled | `--use-uv` |
| `--python-version` | Python version for a new venv (e.g. `3.12`). Requires `--use-uv`, which provisions the interpreter via uv | System default | `--use-uv --python-version=3.12` |
| `--versions` | Version channel: `release` (pin to the golden versions baked into this installer release), `rolling` (latest of everything), or a path to a `.ttis` file for a full non-interactive import | `rolling` | `--versions=release` |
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
| `--metalium-container-script-dir` | Directory where the helper wrapper will be written | `$HOME/.local/bin` | `--metalium-container-script-dir=/usr/local/bin` |
| `--metalium-container-script-name` | Name of the helper wrapper script | `tt-metalium` | `--metalium-container-script-name=metalium` |

### Forge Container Arguments

These apply when the Forge container is enabled (`--install-forge-container`).

| Argument | Description | Default | Example |
|----------|-------------|---------|---------|
| `--forge-image-url` | Container registry URL for the Forge image | `ghcr.io/tenstorrent/tt-xla-slim` | `--forge-image-url=registry.example.com/tt-xla` |
| `--forge-image-tag` | Tag for the Forge image | `latest` | `--forge-image-tag=v1.2.3` |
| `--forge-container-script-dir` | Directory where the helper wrapper will be written | `$HOME/.local/bin` | `--forge-container-script-dir=/usr/local/bin` |
| `--forge-container-script-name` | Name of the helper wrapper script | `tt-forge` | `--forge-container-script-name=forge` |

### Developer / CI Arguments

| Argument | Description | Default | Example |
|----------|-------------|---------|---------|
| `--export-schema` | Export the installer's resolved state to a `.ttis` file after installation. Intended for developers and CI; the resulting file can be replayed with `--versions=<path>` | Empty | `--export-schema=state.ttis` |

## Mode Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--mode-non-interactive` / `--no-mode-non-interactive` | Enable non-interactive mode (no user prompts) | disabled |
| `--mode-container` / `--no-mode-container` | Enable container mode (skips KMD, HugePages, SFPI, and container runtime installation; never reboots) | disabled |
| `--verbose` / `--no-verbose` | Enable verbose output for debugging | disabled |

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

Install in container mode with specific firmware version:
```bash
./install.sh --mode-container --fw-version=80.15.0.0
```

Install using system Python with specific versions:
```bash
./install.sh --python-choice=system-python --kmd-version=1.34 --fw-version=18.3.0
```

Install with Podman instead of Docker (Docker is the default):
```bash
./install.sh --install-container-runtime=podman
```

Install without container runtime and Metalium:
```bash
./install.sh --install-container-runtime=no --no-install-metalium-container
```

Install with custom venv location:
```bash
./install.sh --new-venv-location=/home/janet/venv
```

Use a uv-managed venv on a specific Python version:
```bash
./install.sh --use-uv --python-version=3.12
```

Pin component versions to this release's golden baseline:
```bash
./install.sh --versions=release
```

Install the Forge (tt-xla) container alongside Metalium:
```bash
./install.sh --install-forge-container
```

## Environment Variables

**Note:** Environment variable configuration is deprecated. Use command-line arguments instead.

The installer previously supported environment variables for configuration, but this has been removed in favor of command-line arguments for better clarity and consistency.
