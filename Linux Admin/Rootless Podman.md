# Rootless Podman

- enable the docker compatible socket:
	- rootless: `systemctl --user enable --now podman.socket`
	- rootful: `systemctl enable --now podman.socket`
- set the env var for the socket:
	- rootless: `export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock`
