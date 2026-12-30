# Kickstart

## Setup script

- `src/setup.sh` is the only executable entrypoint: `bash src/setup.sh`. It detects macOS, Linux, and WSL, then selects Homebrew, apt, dnf, or pacman.
- It upgrades **all** outdated system packages before installing packages. Do not execute it merely to test changes.
- Despite the README component list, the script currently installs only `tree` and `curl`; it does not install WezTerm, Helm, or 0xProto Nerd Font. Homebrew must already be installed on macOS.
- Resolution handling reads the `resolution` environment variable. The old `getopts` command-line parsing is commented out, so a `-r` argument currently has no effect.

## WezTerm config

- On this WSL machine, `/mnt/c/Users/kunal/.wezterm.lua` is the live source of truth. A cron job syncs it one-way to `config/.wezterm.lua`; edit the live file and let the sync update the checked-in copy instead of maintaining divergent edits.
- The config contains machine-specific background paths and uses `WSL:Ubuntu-22.04` as the non-macOS default domain. Preserve these unless deliberately changing the machine setup.

## Verification

- No automated tests, lint, formatter, CI, or package manifests are defined. Use `bash -n src/setup.sh` for shell syntax and `git diff --check` for whitespace errors.
