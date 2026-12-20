# Nix flake for sherpa-onnx

> **Archived / Deprecated**: `sherpa-onnx` and `fcitx5-vinput` are now maintained directly in [`nixpkgs`](https://github.com/NixOS/nixpkgs) (`pkgs.sherpa-onnx`, `pkgs.fcitx5-vinput`, `pkgs.fcitx5-vinput-lite`). Please migrate to `nixpkgs` instead (see [vinput-universe/vinput#847](https://github.com/vinput-universe/vinput/issues/847) and [vinput-universe/vinput#866](https://github.com/vinput-universe/vinput/issues/866)). This repository is kept archived only so existing pinned `flake.lock` references do not break.

- It only supports `x86_64-linux` at the moment. PRs for other architectures are welcome!
- Dynamic build is enabled by default. If you want static build, override the package with `sharedLibs = false;`
