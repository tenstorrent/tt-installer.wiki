# How the containerized Metalium installation works

A container is the easiest way to install tt-metalium because it has a complex set of dependencies which are unavailable on all distmributions and systems. To help mitigate some of the UX challenges containers raise, we create a "wrapper script" which is located at `~/.local/bin/tt-metalium`. The script uses Podman to launch the container with some useful options preset for you. Here's the Podman command we use:
```bash
podman run --rm -it \\
  --volume=/dev/hugepages-1G:/dev/hugepages-1G \\
  --volume=\${HOME}:/home/user \\
  --device=/dev/tenstorrent:/dev/tenstorrent \\
  --workdir=/home/user \\
  --env=DISPLAY=\${DISPLAY} \\
  --env=HOME=/home/user \\
  --env=TERM=\${TERM:-xterm-256color} \\
  --network=host \\
  --security-opt label=disable \\
  \${METALIUM_IMAGE} "\$@"
```
This ensures that:
- The container has access to hugepages
- The container has access to your tenstorrent devices
- You can read and write your home directory as yourself
- Networking is as simple as possible

## Modifying your container setup

## Why Podman?