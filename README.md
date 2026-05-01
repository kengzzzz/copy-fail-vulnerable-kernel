# Copy Fail Vulnerable Kernel

This repository exists only to compile a vulnerable Linux kernel for the Copy Fail vulnerability. It is not a general kernel development repo and should be used only for isolated testing or research.

Do not run the resulting kernel on production systems.

## Build

Build the kernel packages with:

```sh
docker compose -f kernel/docker-compose.yml run --rm kernel-builder
```

Built packages are written to `kernel/out/`.

## Structure

`kernel/` contains the Docker-based build setup, patch, saved config, and output artifacts.
