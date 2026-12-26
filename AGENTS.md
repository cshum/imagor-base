# Working in this repository

For automated agents and anyone new here. Only what the code and `README.md` do not already show. Point at the source of a value rather than copying numbers that change.

## Publishing and revision tags

- `.github/workflows/docker.yml` triggers only on `push` to `main` and `workflow_dispatch`. Pull requests run no CI checks, so run `bash -n *.sh` and test Docker changes locally before merging.
- Every job computes its tag via `./image-tag.sh` (`vips<VIPS_VERSION>-r<IMAGOR_BASE_REVISION>`, plus `-ffmpeg<FFMPEG_VERSION>` for ffmpeg variants) and skips the build if GHCR already has a complete `linux/amd64` and `linux/arm64` manifest for that tag.
- Any image change that keeps `VIPS_VERSION` unchanged (build flags, `Dockerfile*`, `build-deps.sh`, `patches/`, or non-vips dependency bumps in `versions.sh`) is skipped on push to `main` unless you bump `IMAGOR_BASE_REVISION` in `versions.sh` or run `workflow_dispatch` with `force_build=true`.
- An `FFMPEG_VERSION`-only bump publishes a new `-ffmpeg<version>` tag on the existing `IMAGOR_BASE_REVISION`, so the libvips base jobs skip and only the ffmpeg layer rebuilds.
- Documentation-only changes (such as `README.md` or this file) must not bump `IMAGOR_BASE_REVISION`.

## Dockerfiles and stages

- `Dockerfile` has two parallel runtime and SDK stage pairs: `builder`/`final`/`sdk` for local `docker build`, and `builder-reuse`/`final-reuse`/`sdk-reuse` used by CI (`build-base` and `build-sdk` in `.github/workflows/docker.yml`). Mirror runtime and `ENV` edits across both pairs (and `Dockerfile.ffmpeg`'s `final` stage when applicable) so local builds and published images stay aligned.
- CI builds all `-dev` variants (both base and ffmpeg) from `Dockerfile.dev`, not from the `dev` targets inside `Dockerfile` or `Dockerfile.ffmpeg`. Keep `-dev` package edits aligned across `Dockerfile.dev` and the local `dev` targets.

## Architecture and flags

- Keep `aarch64` `arch_flags` in `build-env.sh` at `-march=armv8-a`. Higher targets (such as `-march=armv8.2-a+fp16`) emit inline ARMv8.1 LSE atomics that crash with `SIGILL` on ARMv8.0 CPUs (Raspberry Pi 3 and 4). CI verifies each published arm64 image under `QEMU_CPU=cortex-a53`.
- When setting `CGO_CFLAGS`, keep an optimization flag (`-O2` or `-O3`). Setting `CGO_CFLAGS=-I/opt/imagor/include` alone overrides Go's built-in `-g -O2` default and compiles cgo glue at `-O0`.

## Downstream consumers

- Merging here does not update downstream images (`imagor`, `imagorvideo`, `imagorvision`, `imagorface`, `imagor-studio`) until their `Dockerfile` `BASE_IMAGE` pin is updated to the new tag.
