# devops-daily-driver

An Ansible playbook that sets up a Mac for DevOps work: Homebrew packages and apps, Kubernetes / IaC / CI tools, cloud CLIs, editors, the terminal, macOS settings, and the [dotfiles](https://github.com/user-cube/dotfiles) (whose own wiki covers using them: [dotfiles wiki](https://github.com/user-cube/dotfiles/wiki)). It runs on `localhost`, so a run is idempotent: run it again any time to bring a machine in line.

## Start here

- **A new Mac**: [Installing](Installing), then the [Manual steps](Manual-steps).
- **A part only**: [Running parts](Running-parts) (tags: `--tags dotfiles`, `--tags k9s`, …).
- **This machine's choices** (cloud providers, optional tools, your taps): [Configuration](Configuration).

## Pages

| Page | What it covers |
|---|---|
| [Installing](Installing) | prerequisites, a fresh install, the sudo prompt, a dry run |
| [Running parts](Running-parts) | tags by role and area, feature tags, the by-hand ones, one package at a time |
| [Configuration](Configuration) | `host_vars/localhost.yml`: cloud providers, optional tools, dotfiles, folders, custom taps |
| [Roles](Roles) | what each role installs and does |
| [Dotfiles](Dotfiles) | how the playbook installs the dotfiles, and the files it never touches |
| [macOS settings](macOS-settings) | Dock, Finder, keyboard, Spaces, Touch ID for sudo |
| [Desktop and terminal](Desktop-and-terminal) | AeroSpace, borders, SketchyBar, Ghostty + tmux, Neovim |
| [Commit signing](Commit-signing) | GPG setup, or SSH signing through an agent |
| [Raycast](Raycast) | why its settings travel as an export, and the import from Bitwarden |
| [Privacy permissions](Privacy-permissions) | the Accessibility / Automation grants only you can give |
| [Manual steps](Manual-steps) | what the playbook can't automate |
| [Development](Development) | lint, tests, CI (`--check` on macOS), Renovate |
| [Troubleshooting](Troubleshooting) | known failures and fixes |
